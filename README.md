# OpenStack Private Cloud Deployment — Kolla-Ansible (2026.2 Hibiscus)

Infrastructure-as-code repository for deploying and operating an **OpenStack 2026.2 (Hibiscus)** private cloud using containerized services managed by **Kolla-Ansible (`23.0.x`)**.

---

## 1. What is OpenStack?

**OpenStack** is an open-source **cloud operating system** (or cloud computing platform)—not a traditional OS like Windows or Linux that you install directly on a laptop to run everyday applications. Instead of managing a single machine's hardware, OpenStack runs on top of underlying Linux host OSes (such as Ubuntu 24.04) to pool and manage compute, storage, and networking resources across an entire data center.

### How It Differs from a Traditional OS
* **Scope:** A standard OS manages hardware on one server; OpenStack coordinates virtual machines, bare-metal servers, and containers across many hosts.
* **Role:** It acts as an Infrastructure-as-a-Service (IaaS) control layer, letting admins and tenants provision resources on demand via a web dashboard (**Horizon**), CLI, REST APIs, or Terraform/Ansible.
* **Modular Architecture:** Rather than a single monolithic kernel, independent services—such as **Nova** (compute), **Neutron** (networking), **Cinder**/**Swift** (storage), **Keystone** (identity), and **Glance** (images)—work together over message queues and APIs.

---

## 2. Most-Used OpenStack Services & Their Purpose

| Service | Project Name | Core Purpose | Default in Kolla |
| :--- | :--- | :--- | :--- |
| **Identity** | **Keystone** | Central authentication, user/project/role management (RBAC), and service endpoint catalog. | Enabled |
| **Compute** | **Nova** | Schedules and manages VM lifecycle on KVM/QEMU hypervisors. | Enabled |
| **Placement** | **Placement** | Tracks hypervisor resource inventories (vCPU, RAM, disk) and allocations for Nova scheduling. | Enabled |
| **Image** | **Glance** | Stores, registers, and serves bootable VM disk images (`qcow2`, `raw`, ISO). | Enabled |
| **Networking** | **Neutron** | Software-defined networking: provider/VXLAN networks, virtual routers, NAT, Floating IPs, and security groups via Open vSwitch. | Enabled |
| **Dashboard** | **Horizon** | Web-based UI for administrators and tenants to manage cloud resources and view network topologies. | Enabled |
| **Orchestration** | **Heat** | Template-based infrastructure orchestration for launching multi-VM/network stacks automatically. | Enabled |
| **Block Storage** | **Cinder** | Persistent block volumes (LVM, Ceph RBD, SAN) attached to VMs like virtual hard drives. | Optional (`no`) |
| **Object Storage** | **Swift** | Distributed, eventually consistent REST object/blob storage (similar to Amazon S3). | Optional (`no`) |
| **Load Balancer** | **Octavia** | Spins up dedicated Amphora load-balancer VMs to distribute traffic across backend instances. | Optional (`no`) |

---

## 3. OpenStack Release Naming (A to Z)

OpenStack releases every **6 months** (`.1` in spring, `.2` in autumn) using alphabetical codenames:

* **Cycle 1 (`2010` – `2022`, A → Z):** Started with **A**ustin (`2010.1`) and completed all 26 letters at **Z**ed (`2022.2`), named after cities/regions near OpenStack summits.
* **Cycle 2 (`2023` – Present, A → Z Restart):** Restarted at **A** with `YYYY.1`/`YYYY.2` versioning—**A**ntelope (`2023.1`), **B**obcat (`2023.2`), **C**aracal (`2024.1`), **D**almatian (`2024.2`), **E**poxy (`2025.1`), **F**lamingo (`2025.2`), **G**azelle (`2026.1`), and **H**ibiscus (`2026.2`, deployed by Kolla-Ansible `23.0.x`).

---

## 4. Repository Structure & Guide Index

Use the guide matching your current task so steps never overlap:

| File / Path | Purpose | Tracked in Git? |
| :--- | :--- | :--- |
| `README.md` | Cloud overview, repository index, first-time workstation setup, and production `multinode` rack deployment. | Yes |
| `2. VMWARE_SINGLE_NODE_SETUP.md` | VMware Workstation VM hardware sizing, dual-NIC setup (`ens33`/`ens34`), and Ubuntu 24.04.5 OS installation. | Yes |
| `3. INSTALLING_OPENSTACK.md` | Single-node (`all-in-one`) Kolla-Ansible deployment, root-cause fixes, verification commands, and recovery. | Yes |
| `4. HOW TO CLONE AND RUN.md` | Quickstart guide for cloning this repo onto another workstation and deploying to a VM with any static IP. | Yes |
| `all-in-one` | Single-node inventory targeting the lab VM over SSH (`net-admin`). | Yes |
| `multinode` | Multi-node inventory mapping physical rack servers (`control`, `network`, `compute`, `storage`). | Yes |
| `globals.yml` | Sanitized working copy of `/etc/kolla/globals.yml` (interfaces, VIP/IP, release tag, enabled services). | Yes |
| `.gitignore` | Blocks local Python virtual environments (`venv/`) and plaintext secrets (`passwords.yml`) from Git. | Yes |
| `venv/` | Local Python virtual environment holding `kolla-ansible`, `ansible-core`, and `python-openstackclient`. | No (Local only) |
| `/etc/kolla/passwords.yml` | Auto-generated cryptographic passwords and SSH keys for internal OpenStack services. | No (Never commit) |

---

## 5. First-Time Workstation Setup (Fresh Repo Initialization)

*(If cloning an existing setup onto a second machine, follow `4. How to clone and run.md` instead.)*

```bash
# 1. Install system build dependencies for Python virtual environments and C-extensions
sudo apt update
sudo apt install -y git python3-dev libffi-dev gcc libssl-dev python3-venv

# 2. Create and activate an isolated Python virtual environment
python3 -m venv venv
source venv/bin/activate
pip install -U pip

# 3. Install Kolla-Ansible 2026.2 (23.0.x), Ansible Galaxy roles, and OpenStack CLI
pip install --no-cache-dir "kolla-ansible>=23.0.0,<24.0.0" python-openstackclient
kolla-ansible install-deps

# 4. Initialize /etc/kolla templates and generate cryptographic service passwords
sudo mkdir -p /etc/kolla && sudo chown $USER:$USER /etc/kolla
cp -r venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla/
kolla-genpwd
```
*Verification:* `pip show kolla-ansible` outputs version `23.0.x` without a `.dev` suffix.

---

## 6. Production Multi-Node Rack Deployment (`multinode`)

Follow this workflow when deploying across physical rack servers (for single-node VMware lab deployment, proceed directly to `3. INSTALLING_OPENSTACK.md`):

### A. Prepare Target Rack Nodes
1. **OS & SSH:** Install Ubuntu 24.04 LTS or Rocky Linux 9 on each node, distribute your workstation SSH key (`ssh-copy-id user@<node-ip>`), and grant passwordless sudo (`NOPASSWD: ALL`).
2. **Dual NICs / Bonding:** Configure a management interface (or LACP `bond0`) with a static management IP, and leave the external provider interface (`neutron_external_interface`) `UP` with no IP address for Open vSwitch `br-ex`.
3. **Storage:** Provide raw unformatted disks for Ceph OSDs or a `cinder-volumes` LVM volume group for Cinder block storage.

### B. Configure `multinode` & `/etc/kolla/globals.yml`
1. Assign server IPs to `[control]` (3 nodes recommended for HA), `[network]`, `[compute]`, and `[storage]` in `multinode`, then test reachability:
   ```bash
   source venv/bin/activate
   ansible -i multinode all -m ping
   ```
2. Set production HA and network parameters in `/etc/kolla/globals.yml`:
   ```yaml
   kolla_base_distro: "ubuntu"
   openstack_release: "2026.2"
   kolla_internal_vip_address: "<UNUSED_MANAGEMENT_VIP>"
   network_interface: "<MGMT_NIC_OR_BOND0>"
   neutron_external_interface: "<EXTERNAL_NIC>"
   enable_haproxy: "yes"
   enable_cinder: "yes"
   enable_cinder_backend_lvm: "yes"
   ```

### C. Deploy & Sync Config Changes
```bash
# 4-stage production deployment pipeline
kolla-ansible bootstrap-servers -i multinode
kolla-ansible prechecks -i multinode
kolla-ansible deploy -i multinode
kolla-ansible post-deploy -i multinode

# Day-2 reconfiguration & Git sync
kolla-ansible reconfigure -i multinode
cp /etc/kolla/globals.yml .
git add globals.yml multinode
git commit -m "Update production globals.yml and multinode inventory"
env -u VSCODE_GIT_ASKPASS_MAIN -u VSCODE_GIT_ASKPASS_NODE -u GIT_ASKPASS git push
```