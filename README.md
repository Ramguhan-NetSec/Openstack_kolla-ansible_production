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

## Neutron Networking Architecture: ML2/OVS vs. ML2/OVN

OpenStack Neutron supports two primary Open vSwitch-based mechanism drivers in Kolla-Ansible (`neutron_plugin_agent` in `/etc/kolla/globals.yml`): **ML2/OVS** (`openvswitch`) and **ML2/OVN** (`ovn`).

### 1. Core Definitions

* **OVS & ML2/OVS (`openvswitch` — Legacy Architecture):**
  * **Open vSwitch (OVS)** is a production-grade virtual multilayer switch that forwards packets between virtual machines and physical NICs using OpenFlow rules.
  * **ML2/OVS** is OpenStack's traditional Neutron driver built on top of OVS. It relies on centralized Python agents (`neutron-l3-agent`, `neutron-dhcp-agent`, `neutron-metadata-agent`, and `neutron-openvswitch-agent`) communicating over **RabbitMQ RPC**, and implements virtual routers and DHCP servers using Linux network namespaces (`qrouter-*`, `qdhcp-*`), `iptables` NAT rules, and `dnsmasq` processes on dedicated `[network]` nodes.
* **OVN & ML2/OVN (`ovn` — Modern SDN Architecture):**
  * **Open Virtual Network (OVN)** is an open-source SDN control plane developed by the Open vSwitch team that brings native virtual networking (logical switches, distributed logical routers, stateful ACLs, and native DHCP) directly to OVS.
  * **ML2/OVN** replaces Neutron's fragmented Python agents with a declarative database-driven architecture:
    * **Northbound & Southbound OVSDB (`ovn-nb`, `ovn-sb`):** Store desired logical network topologies and compiled physical/OpenFlow bindings.
    * **`ovn-northd`:** Translates Neutron logical networks, routers, and security groups into logical datapath flows.
    * **`ovn-controller`:** Runs locally on every compute and gateway node, programming OpenFlow rules directly into the local `br-int` OVS bridge without RabbitMQ agent bottlenecks.

### 2. Why ML2/OVS Is Being Phased Out

While Kolla-Ansible still keeps `neutron_plugin_agent: "openvswitch"` as its out-of-the-box default, upstream OpenStack treats ML2/OVS as legacy/maintenance mode because of several architectural limits at scale:

* **Centralized Bottlenecks & Hair-Pinning:** Without complex Distributed Virtual Routing (DVR) overrides, East-West traffic between subnets and North-South Floating IP traffic must traverse centralized `[network]` nodes.
* **RabbitMQ RPC Storms:** Every port state change, security group update, or node restart triggers heavy message-queue traffic across multiple Python agents, slowing down convergence.
* **Namespace & Process Overhead:** Each tenant router and subnet spawns separate Linux namespaces (`qrouter-*`, `qdhcp-*`), `dnsmasq` daemons, and large `iptables` chains that are harder to scale and debug at high density.

### 3. What ML2/OVN Brings (Including 2025.2 Flamingo & 2026.2 Hibiscus Updates)

* **Distributed East-West Routing by Default:** Inter-subnet routing between tenant VMs happens directly inside the source compute node's OVS kernel datapath via OpenFlow rules—avoiding hops through a central network node.
* **Native Distributed DHCP & Metadata (No `qdhcp` Namespaces):**
  * OVN intercepts VM DHCP requests directly in OpenFlow and replies locally on the compute node without `dnsmasq` or DHCP agents. In **OpenStack 2026.2 (Hibiscus)**, Kolla-Ansible removed `neutron_ovn_dhcp_agent` completely because OVN natively answers DHCP queries for bare-metal (`external`) ports as well.
  * Starting in **OpenStack 2025.2 (Flamingo)** and continuing in **2026.2 (Hibiscus)**, OpenStack replaced the deprecated `neutron-ovn-metadata-agent` with the unified **`neutron-ovn-agent`** to serve instance metadata locally across nodes.
* **Optional Distributed Floating IPs (North-South):** Enabling `neutron_ovn_distributed_fip: "yes"` allows compute nodes with external provider connectivity to perform 1:1 Floating IP NAT directly rather than hairpinning through centralized gateway nodes.
* **Declarative State & Faster Failover:** Because `ovn-controller` syncs state from Southbound OVSDB relays rather than ephemeral RPC calls, data-plane forwarding continues uninterrupted during control-plane restarts.

### 4. Side-by-Side Comparison & Rollout Strategy

| Capability | ML2/OVS (`openvswitch`) | ML2/OVN (`ovn`) |
| :--- | :--- | :--- |
| **Upstream Lifecycle** | Legacy / maintenance mode | Active modern SDN standard |
| **Control Plane Transport** | RabbitMQ RPC + multiple Python agents | Declarative OVSDB (`ovn-nb` / `ovn-sb`) + `ovn-northd` |
| **East-West Routing** | Centralized in `qrouter-*` namespaces (unless DVR is tuned) | Distributed natively across all compute nodes in OpenFlow |
| **DHCP Implementation** | `neutron-dhcp-agent` + `qdhcp-*` + `dnsmasq` | Native OpenFlow DHCP responder (no DHCP agent required) |
| **Metadata Service** | `neutron-metadata-agent` | Unified **`neutron-ovn-agent`** (introduced in 2025.2 Flamingo) |
| **Role in This Repo** | **Phase 1 (Single-Node Lab):** Exposes explicit `qrouter`/`qdhcp` namespaces and `br-ex` flows for packet-level learning and troubleshooting. | **Phase 2 (Production Rack):** Eliminates network-node bottlenecks and runs the modern production SDN stack. |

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
   - **Management/Internal Interface (e.g., `ens3` / `eno1`):** Configured with a static IP on the internal management subnet.
   - **Neutron External/Provider Interface (e.g., `ens4` / `eno2`):** Link `UP`, **no IP address assigned** (used by Open vSwitch `br-ex` for external/floating IP traffic).
4. **Storage Preparation:**
   - **Ceph:** Attach unformatted raw block devices (no partitions or filesystems).
   - **Cinder LVM:** Create an LVM volume group named `cinder-volumes` on dedicated disks.

### 2.2 Configure `multinode` Inventory & Verify Connectivity
Edit `multinode` and assign your server IPs under their respective groups:
- `[control]` — API services, MariaDB Galera, RabbitMQ, Keystone, Glance, Horizon (3 nodes recommended for production HA).
- `[network]` — Neutron gateway/external connectivity nodes (hosts `qrouter`/`qdhcp` under ML2/OVS, or OVN external gateway chassis under ML2/OVN).
- `[compute]` — KVM/QEMU hypervisors hosting tenant VMs.
- `[storage]` — Cinder volume nodes or Ceph OSD nodes.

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

# Neutron SDN backend:
# - "openvswitch" (default): ML2/OVS (used in single-node lab for namespace inspection)
# - "ovn": Modern distributed ML2/OVN SDN backend (recommended for multi-node production racks)
neutron_plugin_agent: "ovn"

# Optional (only when neutron_plugin_agent is "ovn" and compute nodes have external NICs):
# neutron_ovn_distributed_fip: "yes"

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

# Verify all OpenStack API endpoints, network agents, and hypervisors are online
openstack endpoint list
openstack network agent list
openstack hypervisor list
```
- **Horizon Web Dashboard:** Open `http://<kolla_internal_vip_address>` in a browser. Log in as `admin` using the `keystone_admin_password` value stored in `/etc/kolla/passwords.yml`.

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