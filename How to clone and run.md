# How to Clone and Run OpenStack 2026.2 (Hibiscus) on a New System

When you clone this repository onto a new deployment workstation, Git downloads your tracked configuration files (`globals.yml`, `all-in-one`, `multinode`, and `.md` guides). Local runtime files ignored by `.gitignore` (`venv/` and `/etc/kolla/passwords.yml`) are recreated once on the new workstation using the steps below.

---

## Step 1: Verify the Target VM (`openstack-aio`)

If you have already installed Ubuntu Server 24.04.5 LTS and set a new static IP in Netplan on the target VM, confirm these four items inside the target VM console before running Kolla-Ansible:

```bash
# 1. Confirm management NIC (ens33) has your new static IP and external NIC (ens34) is UP with no IP
ip -br a

# 2. Confirm passwordless sudo is enabled for net-admin
echo "$USER ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/$USER

# 3. Confirm /dev/kvm is present for hardware-accelerated VMs
ls -l /dev/kvm
```
*Expected result:* `ens33` shows your new static IP (e.g., `<NEW_VM_IP>/24`), `ens34` is `UP` without an IP address, and `/dev/kvm` exists.

---

## Step 2: Clone the Repo & Install Kolla-Ansible on the New Workstation

Run these commands on your **deployment workstation** (the machine running Ansible):

```bash
# 1. Install OS packages required for Python virtual environments and C-extensions
sudo apt update
sudo apt install -y git python3-dev libffi-dev gcc libssl-dev python3-venv

# 2. Clone your repository and enter the folder
git clone [https://github.com/Ramguhan-NetSec/Openstack_kolla-ansible_production.git](https://github.com/Ramguhan-NetSec/Openstack_kolla-ansible_production.git)
cd Openstack_kolla-ansible_production

# 3. Create and activate the Python virtual environment
python3 -m venv venv
source venv/bin/activate
pip install -U pip

# 4. Install Kolla-Ansible 2026.2 (23.0.x), Ansible Galaxy collections, and OpenStack CLI
pip install --no-cache-dir "kolla-ansible>=23.0.0,<24.0.0" python-openstackclient
kolla-ansible install-deps
```
*Verification:* `pip show kolla-ansible` displays version `23.0.x`.

---

## Step 3: Initialize `/etc/kolla` & Generate Service Passwords

Kolla-Ansible reads `/etc/kolla/globals.yml` and `/etc/kolla/passwords.yml` by default. Copy the baseline templates into `/etc/kolla`, overwrite `globals.yml` with the working copy from your cloned repo, and generate fresh passwords:

```bash
# 1. Create /etc/kolla and grant ownership to your workstation user
sudo mkdir -p /etc/kolla
sudo chown $USER:$USER /etc/kolla

# 2. Copy default templates (including passwords.yml) into /etc/kolla
cp -r venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla/

# 3. Copy your version-controlled globals.yml into /etc/kolla
cp globals.yml /etc/kolla/globals.yml

# 4. Generate random cryptographic passwords for all OpenStack services
kolla-genpwd
```
*Verification:* `grep '^keystone_admin_password:' /etc/kolla/passwords.yml` prints a generated password string.

---

## Step 4: Set Your New Target IP, Fix `/etc/hosts` & Test SSH

Replace `<YOUR_NEW_VM_IP>` below with the static IP you configured in Netplan on the target VM. This updates both `all-in-one` and `/etc/kolla/globals.yml`, configures passwordless SSH, and maps the target VM's hostname to its new IP in `/etc/hosts` (preventing RabbitMQ `epmd` startup errors):

```bash
# 1. Store your new target VM IP in a variable
NEW_IP="<YOUR_NEW_VM_IP>"

# 2. Replace the old IP (172.16.128.149) with NEW_IP in all-in-one and /etc/kolla/globals.yml
sed -i "s/172\.16\.128\.149/${NEW_IP}/g" all-in-one /etc/kolla/globals.yml

# (Optional) If your NIC names on the new VM are not ens33 and ens34, edit /etc/kolla/globals.yml now:
# nano /etc/kolla/globals.yml

# 3. Confirm active settings in /etc/kolla/globals.yml
grep -v '^[[:space:]]*#' /etc/kolla/globals.yml | grep -v '^[[:space:]]*$'

# 4. Copy your SSH public key to the target VM (generate a key first if needed)
test -f ~/.ssh/id_ed25519 || ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-copy-id net-admin@${NEW_IP}

# 5. Map the target VM's hostname to NEW_IP in /etc/hosts (removes any 127.0.1.1 entry)
ssh net-admin@${NEW_IP} "sudo sed -i \"/\$(hostname)/d\" /etc/hosts && echo \"${NEW_IP} \$(hostname)\" | sudo tee -a /etc/hosts"

# 6. Verify Ansible can reach the target VM
ansible -i all-in-one all -m ping
```
*Verification:* `ansible -i all-in-one all -m ping` outputs `<YOUR_NEW_VM_IP> | SUCCESS => {"ping": "pong"}`.

---

## Step 5: Deploy OpenStack 2026.2 (4 Commands)

Run these four playbooks in order from `Openstack_kolla-ansible_production` (with `(venv)` active):

```bash
# 1. Install Docker Engine, Python Docker SDK, and kernel modules on the target VM
kolla-ansible bootstrap-servers -i all-in-one

# 2. Validate OS, network interfaces, free ports, and configs (--use-test-images is required here)
kolla-ansible prechecks -i all-in-one --use-test-images

# 3. Pull OpenStack 2026.2 images and deploy all core services (300s timeout avoids VM I/O stalls)
kolla-ansible deploy -i all-in-one -e docker_client_timeout=300

# 4. Generate /etc/kolla/admin-openrc.sh and /etc/kolla/clouds.yaml on your workstation
kolla-ansible post-deploy -i all-in-one
```
*Verification:* Every command finishes with `failed=0` in `PLAY RECAP`.

> **Note for Multi-Node Rack Deployments:** When deploying across multiple physical servers instead of a single VM, populate `multinode` with your server IPs, set `kolla_internal_vip_address` to an unused Virtual IP and `enable_haproxy: "yes"` in `/etc/kolla/globals.yml`, and replace `-i all-in-one` with `-i multinode` above.

---

## Step 6: Access Horizon Dashboard & Verify CLI

1. **Get the Horizon Admin Password:**
   ```bash
   grep '^keystone_admin_password:' /etc/kolla/passwords.yml
   ```
2. **Open Horizon in Your Browser:**
   * Navigate to `http://<YOUR_NEW_VM_IP>`
   * Sign in with username `admin` and the password printed above.
3. **Verify Services via OpenStack CLI:**
   ```bash
   source /etc/kolla/admin-openrc.sh
   openstack endpoint list
   openstack hypervisor list
   openstack network agent list
   ```
*Verification:* `openstack hypervisor list` shows `up`, `openstack network agent list` shows `:-)` for Open vSwitch, DHCP, and L3 agents, and the Horizon dashboard loads in your browser.