# OpenStack Private Cloud Deployment — Kolla-Ansible (2026.2 Hibiscus)

Production infrastructure-as-code repository for deploying a multi-node **OpenStack 2026.2 (Hibiscus)** private cloud using containerized services managed by **Kolla-Ansible (`23.0.x`)**.

---

## Repository Structure

| File / Path | Purpose | Tracked in Git? |
| :--- | :--- | :--- |
| `multinode` | Ansible inventory mapping target rack servers to OpenStack roles (`control`, `network`, `compute`, `storage`). | Yes |
| `globals.yml` | Working copy of `/etc/kolla/globals.yml` defining network interfaces, VIP, release tag, and enabled services. | Yes |
| `.gitignore` | Blocks local Python virtual environments (`venv/`) and sensitive secrets (`passwords.yml`) from being committed. | Yes |
| `venv/` | Isolated Python virtual environment holding `kolla-ansible` and `ansible-core`. | **No** (Local only) |
| `/etc/kolla/passwords.yml` | Auto-generated cryptographic passwords and SSH keys for all OpenStack internal services. | **No** (Never commit) |

---

## Part 1: Deployment Host Setup (Completed)

These steps were executed on the deployment workstation to isolate dependencies, install the stable **2026.2 (Hibiscus)** release, and initialize configuration templates.

### 1.1 Install System Prerequisites & Create Virtual Environment
```bash
# Refresh the local apt package index
sudo apt update

# Install system build tools required to compile Python cryptography and network libraries:
# - git: clones Ansible collections and repositories
# - python3-dev, libffi-dev, gcc, libssl-dev: C compiler and headers for Python C-extensions
# - python3-venv: creates isolated Python environments
sudo apt install -y git python3-dev libffi-dev gcc libssl-dev python3-venv

# Create an isolated Python virtual environment named "venv" inside the project directory
python3 -m venv venv

# Activate the virtual environment so pip and kolla-ansible stay isolated from the host OS
source venv/bin/activate

# Upgrade pip inside the virtual environment to avoid dependency resolution issues
pip install -U pip
```

### 1.2 Install Kolla-Ansible 2026.2 (Hibiscus) & Dependencies
```bash
# Install the stable Kolla-Ansible 23.x release (maps to OpenStack 2026.2 Hibiscus) from PyPI
pip install --no-cache-dir "kolla-ansible>=23.0.0,<24.0.0"

# Download required Ansible Galaxy roles and collections (Docker, OpenStack modules, Linux networking)
kolla-ansible install-deps

# Verify the installed package version (must show 23.0.x without a ".dev" suffix)
pip show kolla-ansible
```

### 1.3 Initialize `/etc/kolla` & Generate Service Passwords
```bash
# Create the standard system configuration directory that Kolla-Ansible reads by default
sudo mkdir -p /etc/kolla

# Grant ownership of /etc/kolla to the current user so configs can be edited without sudo
sudo chown $USER:$USER /etc/kolla

# Copy sample globals.yml and passwords.yml templates into /etc/kolla
cp -r venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla/

# Copy the multinode inventory template into the workspace directory
cp venv/share/kolla-ansible/ansible/inventory/multinode .

# Auto-populate /etc/kolla/passwords.yml with strong random passwords for all OpenStack services
kolla-genpwd
```

### 1.4 Initialize Git & Secure Secrets
```bash
# Copy globals.yml into the repo folder so configuration changes can be version-controlled
cp /etc/kolla/globals.yml .

# Create .gitignore to prevent pushing virtual environments or plaintext credentials
cat << 'IGNORE' > .gitignore
venv/
passwords.yml
*.pyc
__pycache__/
IGNORE

# Initialize Git, commit baseline configs, and push to GitHub
# (Unset VS Code askpass variables if pushing from VS Code's integrated terminal)
git init
git add .
git commit -m "First commit"
git branch -M main
git remote add origin [https://github.com/Ramguhan-NetSec/Openstack_kolla-ansible_production.git](https://github.com/Ramguhan-NetSec/Openstack_kolla-ansible_production.git)
env -u VSCODE_GIT_ASKPASS_MAIN -u VSCODE_GIT_ASKPASS_NODE -u GIT_ASKPASS git push -u origin main
```

---

## Part 2: Production Rack Deployment (Next Steps)

Follow these steps once rack hardware, management IPs, and switch VLANs are provisioned.

### 2.1 Prepare Target Rack Servers
Run these checks on every controller, network, compute, and storage node:
1. **OS & Python:** Install a clean supported Linux OS (Ubuntu 24.04 LTS or Rocky Linux 9) with Python 3 installed.
2. **Passwordless SSH & Sudo:** From the deployment host, copy your SSH public key to every target node (`ssh-copy-id user@<node-ip>`) and configure passwordless `sudo` (`NOPASSWD: ALL`) for the deployment user.
3. **Dual Network Interfaces:**
   * **Management/Internal Interface (e.g., `ens3` / `eno1`):** Configured with a static IP on the internal management subnet.
   * **Neutron External/Provider Interface (e.g., `ens4` / `eno2`):** Link `UP`, **no IP address assigned** (used by Open vSwitch `br-ex` for external/floating IP traffic).
4. **Storage Preparation:**
   * **Ceph:** Attach unformatted raw block devices (no partitions or filesystems).
   * **Cinder LVM:** Create an LVM volume group named `cinder-volumes` on dedicated disks.

### 2.2 Configure `multinode` Inventory & Verify Connectivity
Edit `multinode` and assign your server IPs under their respective groups:
* `[control]` — API services, MariaDB Galera, RabbitMQ, Keystone, Glance, Horizon (3 nodes recommended for production HA).
* `[network]` — Neutron L3/DHCP agents and external gateway routing.
* `[compute]` — KVM/QEMU hypervisors hosting tenant VMs.
* `[storage]` — Cinder volume nodes or Ceph OSD nodes.

```bash
# Activate the virtual environment before running Ansible or Kolla commands
source venv/bin/activate

# Test SSH authentication and Python execution across all servers defined in multinode
ansible -i multinode all -m ping
```

### 2.3 Configure `/etc/kolla/globals.yml`
Update the core production parameters in `/etc/kolla/globals.yml`:

```yaml
# Base OS distro running on target rack servers ("ubuntu" or "rocky")
kolla_base_distro: "ubuntu"

# OpenStack release version matching installed Kolla-Ansible 23.0.x
openstack_release: "2026.2"

# Unused Virtual IP (VIP) on the management subnet managed by Keepalived/HAProxy
kolla_internal_vip_address: "<UNUSED_MANAGEMENT_VIP>"

# Primary management/API network interface name on target servers
network_interface: "<MGMT_NIC_NAME>"

# Dedicated unnumbered interface connected to the external/provider switch port
neutron_external_interface: "<EXTERNAL_NIC_NAME>"

# Enable optional production services as required (Keystone, Glance, Nova, Neutron, Horizon are enabled by default)
enable_cinder: "yes"
enable_cinder_backend_lvm: "yes"
# enable_ceph: "yes"
# enable_octavia: "yes"
```

### 2.4 Run the 4-Stage Deployment Pipeline
Execute the deployment playbooks in sequence from the workspace directory:

```bash
# 1. Bootstrap target nodes (installs Docker, container SDKs, kernel modules, and baseline OS tuning)
kolla-ansible bootstrap-servers -i multinode

# 2. Validate network interfaces, VIP availability, free ports, and YAML syntax before making changes
kolla-ansible prechecks -i multinode

# 3. Pull OpenStack 2026.2 container images and deploy all configured services
kolla-ansible deploy -i multinode

# 4. Generate OpenStack admin credential files (/etc/kolla/admin-openrc.sh and /etc/kolla/clouds.yaml)
kolla-ansible post-deploy
```

### 2.5 Verify Access (Horizon UI & OpenStack CLI)
```bash
# Install the OpenStack command-line client inside the virtual environment
pip install python-openstackclient

# Load admin environment variables
source /etc/kolla/admin-openrc.sh

# Verify all OpenStack API endpoints and hypervisors are online
openstack endpoint list
openstack hypervisor list
```
* **Horizon Web Dashboard:** Open `http://<kolla_internal_vip_address>` in a browser. Log in as `admin` using the `keystone_admin_password` value stored in `/etc/kolla/passwords.yml`.

---

## Part 3: Day-2 Operations & Syncing Config Changes to GitHub

Whenever `/etc/kolla/globals.yml` is updated for service changes or reconfigurations:

```bash
# 1. Apply updated /etc/kolla/globals.yml settings to the running OpenStack cluster
kolla-ansible reconfigure -i multinode

# 2. Copy the updated globals.yml back into the Git repository folder
cp /etc/kolla/globals.yml .

# 3. Stage, commit, and push the configuration update to GitHub
git add globals.yml
git commit -m "Update globals.yml configuration"
env -u VSCODE_GIT_ASKPASS_MAIN -u VSCODE_GIT_ASKPASS_NODE -u GIT_ASKPASS git push
```