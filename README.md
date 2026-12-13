# OpenStack Private Cloud Deployment — Kolla-Ansible (2026.2 Hibiscus)

Infrastructure-as-code repository for deploying and operating an **OpenStack 2026.2 (Hibiscus)** private cloud using containerized services managed by **Kolla-Ansible (`23.0.x`)**.

---

## 1. What is OpenStack?

**OpenStack** is an open-source **cloud operating system** (or cloud computing platform)—not a traditional OS like Windows or Linux that you install directly on a laptop to run everyday applications. Instead of managing a single machine's hardware, OpenStack runs on top of underlying Linux host OSes (such as Ubuntu 24.04) to pool and manage compute, storage, and networking resources across an entire data center.

### How It Differs from a Traditional OS
* **Scope:** A standard OS manages hardware on one server; OpenStack coordinates virtual machines, bare-metal servers, and containers across many hosts.
* **Role:** It acts as an Infrastructure-as-a-Service (IaaS) control layer, letting admins and tenants provision resources on demand via a web dashboard (**Horizon**), CLI, REST APIs, or Terraform/Ansible.
* **Modular Architecture:** Rather than a single monolithic kernel, independent services—such as **Nova** (compute), **Neutron** (networking), **Cinder**/**Swift** (storage), **Keystone** (identity), and **Glance** (images)—work together over message queues and APIs.

### Governance, Origins & Release Milestones
OpenStack is not owned by a single vendor. It is licensed under the **Apache License 2.0**, governed by the non-profit **Open Infrastructure Foundation** (formerly the OpenStack Foundation), and built by a global community alongside contributing companies such as Red Hat, Canonical, Mirantis, and Rackspace.

* **July 2010 — Project Launch:** Founded as a joint open-source initiative combining **NASA's Nebula** compute platform and **Rackspace's Cloud Files** object storage.
* **2012 – 2020 — Foundation Governance:** Transferred to the independent OpenStack Foundation in 2012, which expanded into the **Open Infrastructure Foundation** in 2020 to steward open-source cloud, container, and edge infrastructure projects.
* **April 2026 — `2026.1` (Gazpacho):** Released as the 33rd major OpenStack version (and a SLURP milestone).
* **Autumn 2026 — `2026.2` (Hibiscus):** Released as the 34th major version—the active release deployed in this repository via Kolla-Ansible `23.0.x`.

---

## 2. OpenStack Services, Observability & Ecosystem Stack

### 2A. Core & Advanced OpenStack Services

Core services are enabled automatically by Kolla-Ansible (`enable_openstack_core: true`), while advanced infrastructure services are toggled on in `/etc/kolla/globals.yml` as needed:

| Category | Service | Project Name | Core Purpose | Default in Kolla (`globals.yml`) |
| :--- | :--- | :--- | :--- | :--- |
| **Core** | **Identity** | **Keystone** | Central authentication, user/project/role management (RBAC), and service endpoint catalog. | Enabled |
| **Core** | **Compute** | **Nova** | Schedules and manages VM lifecycle on KVM/QEMU hypervisors. | Enabled |
| **Core** | **Placement** | **Placement** | Tracks hypervisor resource inventories (vCPU, RAM, disk) and allocations for Nova scheduling. | Enabled |
| **Core** | **Image** | **Glance** | Stores, registers, and serves bootable VM disk images (`qcow2`, `raw`, ISO). | Enabled |
| **Core** | **Networking** | **Neutron** | Software-defined networking: provider/VXLAN networks, virtual routers, NAT, Floating IPs, and security groups. | Enabled |
| **Core** | **Dashboard** | **Horizon** | Classic Django-based web UI for admins and tenants to manage cloud resources and network topologies. | Enabled |
| **Core** | **Orchestration** | **Heat** | Template-based infrastructure orchestration for launching multi-VM/network stacks and auto-scaling. | Enabled |
| **Storage** | **Block Storage** | **Cinder** | Persistent block volumes (LVM, Ceph RBD, SAN) attached to VMs like virtual hard drives. | Optional (`enable_cinder: "no"`) |
| **Storage** | **Object Storage** | **Swift** | Distributed, eventually consistent REST object/blob storage (similar to Amazon S3). | Optional (`enable_swift: "no"`) |
| **Storage** | **Shared File Systems** | **Manila** | Provisioned shared file storage (NFS, CephFS) mounted concurrently across multiple VMs (similar to AWS EFS). | Optional (`enable_manila: "no"`) |
| **Networking** | **Load Balancer** | **Octavia** | Spins up dedicated Amphora load-balancer VMs to distribute L4/L7 traffic across backend instances. | Optional (`enable_octavia: "no"`) |
| **Networking** | **DNS-as-a-Service** | **Designate** | Automates DNS zones and records for Neutron Floating IPs and instance hostnames. | Optional (`enable_designate: "no"`) |
| **Containers** | **Container Infra** | **Magnum** | Provisions and manages production Kubernetes clusters on OpenStack VMs or bare metal using Cluster API / Heat. | Optional (`enable_magnum: "no"`) |
| **Security** | **Key Manager** | **Barbican** | Securely stores TLS certificates, encryption keys, and secrets (required for Octavia HTTPS and Cinder encryption). | Optional (`enable_barbican: "no"`) |
| **Hardware** | **Bare Metal** | **Ironic** | Provisions physical rack servers directly via IPMI/Redfish and PXE without a hypervisor layer. | Optional (`enable_ironic: "no"`) |
| **Database** | **Database-as-a-Service** | **Trove** | Automates provisioning, backups, and replication for relational and NoSQL databases (MariaDB, PostgreSQL, Redis). | Optional (`enable_trove: "no"`) |
| **Resilience** | **Instance HA** | **Masakari** | Detects compute host or VM failures and automatically evacuates/restarts affected instances on healthy hosts. | Optional (`enable_masakari: "no"`) |
| **Dashboard** | **Modern Web UI** | **Skyline** | Next-generation React/FastAPI web console complementing or replacing Horizon in modern OpenStack clouds. | Optional (`enable_skyline: "no"`) |

---

### 2B. Telemetry, Cost Rating (Billing) & Observability Tools

Kolla-Ansible deploys both **native OpenStack metering/rating services** (used for usage tracking, auto-scaling, and showback/chargeback) and **third-party open-source observability tools** (used for cluster health monitoring and centralized log analysis):

| Type | Tool / Service | Role & Purpose | Default in Kolla (`globals.yml`) |
| :--- | :--- | :--- | :--- |
| **OpenStack Metering** | **Ceilometer** | Collects and normalizes resource usage meters (vCPU hours, RAM, disk I/O, network traffic, volume GB) across OpenStack services. | Optional (`enable_ceilometer: "no"`) |
| **OpenStack Time-Series** | **Gnocchi** | High-scale time-series database designed to store, index, and aggregate Ceilometer resource metrics efficiently. | Optional (`enable_gnocchi: "no"`) |
| **OpenStack Alarming** | **Aodh** | Evaluates metric thresholds from Gnocchi/Prometheus and triggers webhooks or Heat auto-scaling policies. | Optional (`enable_aodh: "no"`) |
| **OpenStack Cost Rating** | **CloudKitty** | **Rating-as-a-Service** engine that maps Ceilometer/Gnocchi or Prometheus usage metrics to pricing rules (hashmap/scripts) to calculate tenant costs for **showback and chargeback**. *(External ERP/billing tools handle tax and invoicing.)* | Optional (`enable_cloudkitty: "no"`) |
| **Third-Party Monitoring** | **Prometheus** | Non-OpenStack time-series monitoring server deployed by Kolla to scrape host (`node_exporter`), container (`cAdvisor`), MariaDB, RabbitMQ, HAProxy, and OpenStack exporter metrics. | Optional (`enable_prometheus: "no"`) |
| **Third-Party Dashboards** | **Grafana** | Non-OpenStack visualization UI querying Prometheus (and Gnocchi) to display hypervisor load, API latency, and service health dashboards. | Optional (`enable_grafana: "no"`) |
| **Third-Party Logging** | **Fluentd & OpenSearch** | Non-OpenStack centralized logging pipeline: **Fluentd** collects container logs from every node and ships them to **OpenSearch** for indexing and troubleshooting. | `fluentd: "yes"` / `opensearch: "no"` |

---

### 2C. Automation & Infrastructure-as-Code (IaC) on OpenStack

In production private clouds, engineers rarely build tenant workloads manually through the Horizon GUI—instead combining **Terraform/OpenTofu** for cloud resource lifecycle and **Ansible** for deployment and OS configuration:

| Tool | Layer / Scope | How It Is Used with OpenStack | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Ansible** (`kolla-ansible` & `openstack.cloud`) | **Cloud Deployment & Day-2 Configuration** | **Kolla-Ansible** deploys and upgrades the OpenStack control/data plane itself; the **`openstack.cloud`** Ansible collection configures guest OS packages, users, and services over SSH. | Deploying OpenStack clusters and managing software configuration inside VMs. |
| **Terraform / OpenTofu** (`terraform-provider-openstack`) | **Declarative Tenant Provisioning (IaC)** | Calls OpenStack REST APIs (Keystone, Neutron, Nova, Cinder) to create networks, routers, security groups, Floating IPs, and VMs while tracking resource state in `.tfstate`. | Repeatable multi-tier environments, CI/CD pipelines, and multi-cloud parity. |
| **OpenStack Heat** | **Native OpenStack Orchestration** | Uses YAML Heat Orchestration Templates (HOT) stored inside OpenStack without external state files; integrates directly with **Aodh/Ceilometer** for native VM auto-scaling. | Event-driven auto-scaling groups and self-contained OpenStack templates. |
| **Cloud-init & Packer** | **VM Bootstrapping & Golden Images** | **Cloud-init** runs inside guest VMs on first boot to inject SSH keys, network configs, and startup scripts from Nova metadata; **Packer** builds pre-hardened `qcow2` images and uploads them to Glance. | Fast VM boot times and zero-touch instance initialization. |

---

### 2D. Other Essential Production Infrastructure Pillars

Beyond the OpenStack API services above, a production private cloud typically relies on four foundational components:

1. **Software-Defined Storage Backend (Ceph):** Production clusters usually integrate an external or hyperconverged **Ceph** cluster providing replicated/erasure-coded storage across **Cinder** (RBD block volumes), **Nova** (shared ephemeral disks enabling live VM migration), **Manila** (CephFS), and **RGW** (S3-compatible object storage).
2. **Virtual Networking Data Plane (OVS / OVN):** **Open vSwitch (OVS)** or **OVN (Open Virtual Network)** handles L2/L3 virtual switching, VXLAN/Geneve overlay tunnels, and Distributed Virtual Routing (DVR) so East-West VM traffic routes directly on compute hosts without bottlenecking central network nodes.
3. **Control-Plane High Availability (HAProxy + Keepalived + Galera + RabbitMQ):** Multi-node deployments (`multinode`) run 3 controller nodes where **Keepalived** manages the floating Virtual IP (`kolla_internal_vip_address`), **HAProxy** load-balances API traffic, **MariaDB Galera** provides synchronous multi-master database clustering, and **RabbitMQ** handles inter-service RPC messaging.
4. **TLS Encryption & Identity Federation:** Production deployments enable internal and external TLS certificates (`kolla_enable_tls_external` / `kolla_enable_tls_internal`) and connect **Keystone** to corporate LDAP/Active Directory or OpenID Connect (OIDC) for single sign-on.

## 3. OpenStack Release Naming (A to Z)

OpenStack releases every **6 months** (`.1` in spring, `.2` in autumn) using alphabetical codenames:

* **Cycle 1 (`2010` – `2022`, A → Z):** Started with **A**ustin (`2010.1`) and completed all 26 letters at **Z**ed (`2022.2`), named after cities/regions near OpenStack summits.
* **Cycle 2 (`2023` – Present, A → Z Restart):** Restarted at **A** with `YYYY.1`/`YYYY.2` versioning—**A**ntelope (`2023.1`), **B**obcat (`2023.2`), **C**aracal (`2024.1`), **D**almatian (`2024.2`), **E**poxy (`2025.1`), **F**lamingo (`2025.2`), **G**azelle (`2026.1`), and **H**ibiscus (`2026.2`, deployed by Kolla-Ansible `23.0.x`).

---

## 3. OpenStack Release Naming (A to Z)

OpenStack releases every **6 months** (`.1` in spring, `.2` in autumn) using alphabetical codenames:

* **Cycle 1 (`2010` – `2022`, A → Z):** Started with **A**ustin (`2010.1`) and completed all 26 letters at **Z**ed (`2022.2`), named after cities/regions near OpenStack summits.
* **Cycle 2 (`2023` – Present, A → Z Restart):** Restarted at **A** with `YYYY.1`/`YYYY.2` versioning—**A**ntelope (`2023.1`), **B**obcat (`2023.2`), **C**aracal (`2024.1`), **D**almatian (`2024.2`), **E**poxy (`2025.1`), **F**lamingo (`2025.2`), **G**azpacho (`2026.1`, SLURP), and **H**ibiscus (`2026.2`, deployed by Kolla-Ansible `23.0.x`).
* **Upcoming Release (`2027.1` Indri):** Projected for **March 24, 2027** and designated as a **SLURP** (Skip Level Upgrade Release Process) release, allowing operators on `2026.1` Gazpacho to skip `2026.2` Hibiscus and upgrade directly to `2027.1` Indri.

---

## 4. End-to-End Architecture: Authentication, Messaging & VM Provisioning Flow

OpenStack services are decoupled microservices that do not query each other's databases directly. Instead, they coordinate through **HTTP REST APIs**, a **centralized RabbitMQ RPC message bus**, a **shared MariaDB database**, and **Memcached**:

```text
[User: Horizon / CLI / Terraform]
        │
        ├── 1. Authenticate (REST) ─────────► [Keystone] ──► Issues Fernet Token (cached in Memcached)
        │
        └── 2. POST /servers (REST + Token) ► [nova-api] ──► Writes initial BUILD record to [MariaDB]
                                                  │
                                          3. rpc.call via [RabbitMQ]
                                                  ▼
                                           [nova-scheduler] ◄── Queries free vCPU/RAM/Disk ──► [Placement API]
                                                  │
                                          4. rpc.cast via [RabbitMQ] (to selected host)
                                                  ▼
                                           [nova-compute] (Hypervisor Host)
                                             ├── 5. Downloads OS image (REST) ───► [Glance]
                                             ├── 6. Requests port/IP/SG (RPC) ───► [Neutron] ──► Wires tap to OVS br-int
                                             ├── 7. Attaches block volume (opt) ─► [Cinder]
                                             └── 8. Boots KVM domain (libvirt) ──► Updates ACTIVE state in [MariaDB]
```

### Step-by-Step Provisioning Lifecycle
1. **Authentication (`Keystone` + `Memcached`):** The client (Horizon, `openstack` CLI, or Terraform) sends credentials to **Keystone**, which verifies them against **MariaDB** and returns a scoped **Fernet token** plus the **Service Catalog** (endpoint URLs for Nova, Neutron, Glance, etc.). Subsequent API requests validate this token via **Memcached** without repeatedly querying MariaDB.
2. **API Ingestion (`nova-api` + `MariaDB`):** The client sends a `POST /servers` request with the token, flavor ID, image ID, and network UUID to `nova-api`. After validating the token with Keystone, `nova-api` writes the initial instance record (`vm_state = building`) to **MariaDB** and publishes a scheduling request onto **RabbitMQ**.
3. **Host Selection & Resource Claim (`nova-scheduler` + `Placement`):** `nova-scheduler` consumes the message from RabbitMQ and queries the **Placement** service (`placement-api`) for compute nodes matching the requested vCPUs, RAM, disk, and CPU traits. After filtering and weighing candidates, `nova-scheduler` claims the resource allocation in Placement and sends an asynchronous `rpc.cast` through **RabbitMQ** to the chosen hypervisor's `nova-compute` queue.
4. **Image, Network & Storage Wiring (`nova-compute` + `Glance` + `Neutron` + `Cinder`):**
   * **Image:** `nova-compute` pulls the `qcow2`/`raw` image from **Glance** over HTTP and caches it locally on the compute node.
   * **Networking:** `nova-compute` calls **Neutron** (`neutron-server`), which allocates a MAC/IP in MariaDB and dispatches RPC messages via **RabbitMQ** to the host's **OVS agent** and **DHCP agent** (`dnsmasq`) to plug a `tap` interface into `br-int` and apply security group rules.
   * **Storage (Optional):** If booting from a persistent volume, `nova-compute` calls **Cinder** to attach the iSCSI/RBD block target.
5. **Hypervisor Boot (`libvirt` / `KVM`):** `nova-compute` generates the libvirt XML definition, launches the KVM virtual machine, and updates the instance status to `ACTIVE` in **MariaDB**.

### How RPC (`oslo.messaging`) & REST APIs Coordinate Services

**RPC (Remote Procedure Call)** allows one OpenStack component to execute a function inside another component running in a separate container or server across the network. Implemented by the **`oslo.messaging`** library on top of **RabbitMQ**, services exchange structured JSON payloads containing the target method name and arguments:

* **HTTP REST APIs (External & Cross-Project Boundaries):** Used when users, Terraform, Horizon, or a separate OpenStack project call a service endpoint (e.g., `nova-api`, `placement-api`, `glance-api`). REST is stateless, load-balanced behind HAProxy, and enforces Keystone tokens on every request.
* **RPC over RabbitMQ (Internal Service-to-Agent Orchestration):** Used inside a multi-component service (such as `nova-api` → `nova-scheduler` → `nova-compute`, or `neutron-server` → OVS/L3/DHCP agents). Compute and network agents do not expose public HTTP ports; instead, they maintain outbound connections to RabbitMQ and listen on their assigned queues.

| RPC Mode | Behavior | How RabbitMQ Handles It | Real OpenStack Example |
| :--- | :--- | :--- | :--- |
| **`rpc.call`** *(Synchronous)* | **Request–Reply:** The sender pauses and waits until the remote worker finishes executing the function and returns a result (or times out). | Publishes to the target queue with a `reply_to` correlation ID; the worker sends the return value back via a temporary reply queue. | **`select_destinations`:** Asking `nova-scheduler` to evaluate hypervisors and return the selected host before booting. |
| **`rpc.cast`** *(Asynchronous)* | **Fire-and-Forget:** The sender places the command onto the queue and immediately continues without waiting for completion or a return value. | Publishes the message to the target queue (`compute.<hostname>` or `q-agent-notifier-*`) with no reply queue; the worker updates **MariaDB** when done. | **`build_and_run_instance`:** Telling `nova-compute` on a hypervisor to boot a VM, or `neutron-server` telling OVS/DHCP agents to apply port rules. |

### Centralized Data Stores vs. Message Broker

| Component | Role in Cluster | What It Stores / Handles | Persistence |
| :--- | :--- | :--- | :--- |
| **RabbitMQ** | **Centralized Message Bus (RPC)** | Asynchronous task queues and RPC messages between `nova-api`, `nova-scheduler`, `nova-compute`, `neutron-server`, `neutron` agents, and `cinder`. | **Transient** — messages are deleted once acknowledged by the receiving worker. |
| **MariaDB (Galera)** | **Persistent State Database** | Relational state and metadata: users/projects (Keystone), VM instances/flavors (Nova), resource inventories (Placement), networks/subnets/ports/Floating IPs/security groups (Neutron), and image/volume metadata. | **Permanent** — backed by Docker volumes on disk (replicated across 3 controllers in `multinode`). |
| **Memcached** | **In-Memory Cache** | Keystone Fernet tokens, catalog lookups, and Horizon session data to reduce MariaDB load. | **Volatile (RAM)** — automatically regenerated on expiry or restart. |
| **Glance / Cinder / Ceph** | **Bulk Data Backends** | Actual binary disk images (Glance filesystem/Swift/Ceph) and VM block storage volumes (LVM/Ceph RBD). | **Permanent** — stored outside MariaDB on dedicated disks or Ceph OSDs. |

## 5. Heat vs. Terraform & Service Dependency Rules

### 5A. Heat vs. Terraform — Which One to Use and Why?

| Criteria | OpenStack Heat | Terraform / OpenTofu (`openstack` provider) |
| :--- | :--- | :--- |
| **Execution Model** | Native OpenStack service running inside the control plane (`heat-api` / `heat-engine`). | External client-side CLI/CI-CD binary calling OpenStack REST APIs. |
| **Template Language** | HOT (Heat Orchestration Template) in YAML. | HCL (HashiCorp Configuration Language). |
| **State Tracking** | Stored inside OpenStack's MariaDB database (`heat` stack records). | Stored in an external state backend (S3/Swift/GitLab/local `.tfstate`) with drift detection (`terraform plan`). |
| **Multi-Cloud & Ecosystem** | OpenStack-only. | Works identically across OpenStack, AWS, GCP, Kubernetes, pfSense, and DNS providers. |
| **Native Auto-Scaling** | Integrates directly with **Aodh** alarms and **Ceilometer/Gnocchi** metrics to scale VMs automatically without external runners. | Requires external CI/CD triggers or custom webhooks to re-apply scaling changes. |

**Which to Choose:**
* **Use Terraform / OpenTofu as your primary IaC tool** for provisioning networks, routers, security groups, Floating IPs, and VMs—it provides `plan` previews before making changes, integrates cleanly into Git CI/CD pipelines, and transfers directly to public cloud and Kubernetes workflows.
* **Use Heat specifically when** you need native OpenStack **auto-scaling groups** driven by Aodh/Ceilometer alarms, or when deploying OpenStack services that internally generate Heat stacks (such as **Magnum**).

### 5B. Service Dependency Rules (What Must Stay Enabled?)

A common misconception is that all default services must stay enabled even when unused. In Kolla-Ansible, dependencies fall into three tiers:

1. **Mandatory Core Control Plane (Always Required):**
   * **Keystone, MariaDB, RabbitMQ, Memcached:** Every OpenStack service depends on these four for authentication, state persistence, messaging, and token caching.
   * **Placement (`placement-api`):** **Required by Nova.** Even though Placement is a separate service, disabling it prevents `nova-scheduler` from finding hypervisors or booting VMs.
2. **Independent Core Services (Disable If Unused):**
   * **Heat (`enable_heat`):** Core VM and network operations (`Nova`, `Neutron`, `Glance`, `Cinder`, `Horizon`) do **not** require Heat. You can disable Heat (`enable_heat: "no"`) unless you enable **Magnum** (which relies on Heat templates by default to provision Kubernetes clusters).
   * **Horizon (`enable_horizon`):** Safe to disable on API-only or headless edge clusters managed exclusively via CLI/Terraform.
3. **Conditional Dependencies for Optional Add-Ons:**
   * **Barbican (`enable_barbican: "yes"`):** Required if you enable TLS/HTTPS listeners on **Octavia** load balancers or volume encryption in **Cinder**.
   * **Ceilometer + Gnocchi (`enable_ceilometer: "yes"`, `enable_gnocchi: "yes"`):** Required if you enable **Aodh** auto-scaling or **CloudKitty** usage rating/billing.

## 6. Repository Structure & Guide Index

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

## 7. First-Time Workstation Setup (Fresh Repo Initialization)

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

## 8. Production Multi-Node Rack Deployment (`multinode`)

Follow this workflow when deploying across physical rack servers (for single-node VMware lab deployment, proceed directly to `3. INSTALLING_OPENSTACK.md`):

### A. Prepare Target Rack Nodes
1. **OS & Python:** Install Ubuntu 24.04 LTS or Rocky Linux 9 on each target node with Python 3 installed.
2. **SSH Key-Based Auth & Sudo:** Generate an Ed25519 SSH keypair on the deployment workstation and copy the public key to every rack node (`ssh-copy-id user@<node-ip>`). Key-based login authenticates cryptographically without sending passwords over the network, and temporary `NOPASSWD: ALL` sudo allows Ansible to configure Docker, kernel modules, and Open vSwitch non-interactively.
3. **Dual NICs / Bonding:** Configure a management interface (or LACP `bond0`) with a static management IP, and leave the external provider interface (`neutron_external_interface`) `UP` with no IP address for Open vSwitch `br-ex`.
4. **Storage:** Provide raw unformatted disks for Ceph OSDs or a `cinder-volumes` LVM volume group for Cinder block storage.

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

### D. Post-Deployment SSH & Access Hardening (Production Best Practices)
Once `kolla-ansible deploy` and `post-deploy` succeed across your rack nodes, apply these four controls to harden remote access:

1. **Use a Passphrase-Protected Deployment Key with `ssh-agent`:**
   Protect the workstation private key with a passphrase on disk and load it into memory only during maintenance windows:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_prod
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519_prod
   ```
2. **Disable SSH Password Authentication on All Rack Nodes:**
   After verifying key-based login works, turn off password logins so attackers cannot brute-force accounts over SSH. On Ubuntu 24.04, place the drop-in file at `01-ssh-hardening.conf` so it takes precedence over `50-cloud-init.conf`:
   ```bash
   echo -e "PasswordAuthentication no\nPubkeyAuthentication yes" | sudo tee /etc/ssh/sshd_config.d/01-ssh-hardening.conf
   sudo sshd -T | grep -i passwordauthentication
   sudo systemctl reload ssh
   ```
3. **Restrict Port `22` to the Bastion / Management Subnet:**
   Configure `ListenAddress <NODE_MGMT_IP>` in `/etc/ssh/sshd_config.d/01-ssh-hardening.conf` so `sshd` listens only on the management NIC, and allow TCP port `22` exclusively from your bastion or deployment workstation IP via host firewall (`ufw`/`firewalld`) and switch ACLs.
4. **Scope `NOPASSWD` Sudo to Automation Accounts Only:**
   During `bootstrap-servers`, Kolla-Ansible creates an internal `kolla` user with a dedicated SSH keypair (stored in `/etc/kolla/passwords.yml`) for day-2 lifecycle runs. Remove `NOPASSWD: ALL` from personal engineer accounts after deployment so interactive administrative commands require a password.