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

---
## 6. Repository Structure & Guide Index

Use the guide matching your current task so steps never overlap:

| File / Path | Purpose | Tracked in Git? |
| :--- | :--- | :--- |
| `README.md` | Cloud overview, repository index, first-time workstation setup, and production `multinode` rack deployment. | Yes |
| `2. VMWARE_SINGLE_NODE_SETUP.md` | VMware Workstation VM hardware sizing, dual-NIC setup (`ens33`/`ens34`), and Ubuntu 24.04.5 OS installation. | Yes |
| `3. INSTALLING_OPENSTACK.md` | Single-node (`all-in-one`) Kolla-Ansible deployment, root-cause fixes, verification commands, and recovery. | Yes |
| `4. HOW TO CLONE AND RUN.md` | Quickstart guide for cloning this repo onto another workstation and deploying to a VM with any static IP. | Yes |
| `5. OPENSTACK_NETWORKING_LAB.md` | 20-topic practical networking lab (Horizon GUI → Under-the-Hood → Terraform IaC). | Yes |
| `6. UNDER_THE_HOOD_INSPECTION.md` | Read-only inspection cheat sheet for MariaDB, RabbitMQ, Memcached, OVS, namespaces, and live logs. | Yes |
| `terraform-lab/` | Terraform IaC configuration recreating the multi-subnet OpenStack networking lab declaratively. | Yes (Code only) |
| `all-in-one` | Single-node inventory targeting the lab VM over SSH (`net-admin`). | Yes |
| `multinode` | Multi-node inventory mapping physical rack servers (`control`, `network`, `compute`, `storage`). | Yes |
| `globals.yml` | Sanitized working copy of `/etc/kolla/globals.yml` (interfaces, VIP/IP, release tag, enabled services). | Yes |
| `.gitignore` | Blocks local Python virtual environments (`venv/`), Terraform state/plugins, and plaintext secrets (`passwords.yml`) from Git. | Yes |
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

> **Credential Rule:** Run `kolla-genpwd` **only once** when initializing a new cluster. Each cluster gets its own unique `/etc/kolla/passwords.yml` (kept out of Git via `.gitignore`). Do not re-run `kolla-genpwd` after `kolla-ansible deploy` finishes, as regenerating passwords will break authentication between running containers.

```
*Verification:* `pip show kolla-ansible` outputs version `23.0.x` without a `.dev` suffix.

---

## 8. Production Multi-Node Rack Deployment (`multinode`)

Follow this workflow when deploying across physical rack servers (for single-node VMware lab deployment, follow `3. INSTALLING_OPENSTACK.md` instead).

---

### A. Prepare Target Rack Nodes (Run on Each Server)

Before running Kolla-Ansible from your deployment workstation, prepare every controller, network, compute, and storage server:

#### 1. Verify OS & Python 3
Install Ubuntu 24.04 LTS or Rocky Linux 9 on each server and confirm Python 3 is available (Ansible requires Python 3 on target nodes to run automation modules):
```bash
# Check OS version and confirm Python 3 is installed
cat /etc/os-release | grep PRETTY_NAME
python3 --version
```

#### 2. Set Up SSH Key Authentication & Temporary Passwordless `sudo`
Ansible connects to every rack server over SSH to install packages and configure containers. Using an **SSH cryptographic key pair** lets Ansible log in securely without typing passwords, while `NOPASSWD: ALL` lets `sudo` run without pausing for an interactive password prompt:
```bash
# --- Run on your DEPLOYMENT WORKSTATION ---
# Generate an Ed25519 SSH key pair (skips if you already have one)
test -f ~/.ssh/id_ed25519 || ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519

# Copy your PUBLIC key (~/.ssh/id_ed25519.pub) to each target rack server
# You will enter the server's password once here; after this, SSH uses your private key automatically
ssh-copy-id net-admin@<NODE_MGMT_IP>

# Test key-based login and grant passwordless sudo on the target server (-t allocates a terminal for sudo)
ssh -t net-admin@<NODE_MGMT_IP> 'echo "net-admin ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/net-admin && sudo chmod 440 /etc/sudoers.d/net-admin'
```

#### 3. Configure Dual Network Interfaces (Management NIC + Unnumbered External NIC)
Every network/compute node needs two network paths: one with a static IP for management/API traffic, and a second interface left **without an IP** so Open vSwitch (`br-ex`) can take Layer 2 ownership of external traffic:
```bash
# --- Run on each TARGET RACK SERVER ---
# 1. Check exact physical NIC names on the server (e.g., ens3/ens4 or eno1/eno2)
ip -br a

# 2. Configure static management IP and unnumbered external NIC via Netplan (Ubuntu 24.04)
cat << 'EOF' | sudo tee /etc/netplan/01-openstack-rack.yaml
network:
  version: 2
  ethernets:
    # Management NIC: static IP for SSH, OpenStack APIs, MariaDB, and RabbitMQ
    ens3:
      dhcp4: false
      addresses:
        - <NODE_MGMT_IP>/24
      routes:
        - to: default
          via: <MGMT_GATEWAY_IP>
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
    # External / Provider NIC: link UP at Layer 2 with NO IP (used by OVS br-ex)
    ens4:
      dhcp4: false
      dhcp6: false
EOF

# Restrict file permissions (Netplan requires 600) and apply network settings
sudo chmod 600 /etc/netplan/01-openstack-rack.yaml
sudo netplan apply

# Map the server's own hostname to its management IP (prevents RabbitMQ epmd 127.0.1.1 startup errors)
sudo sed -i "/$(hostname)/d" /etc/hosts
echo "<NODE_MGMT_IP> $(hostname)" | sudo tee -a /etc/hosts
```

#### 4. Prepare Storage Disks (Cinder LVM or Ceph)
On `[storage]` nodes, prepare your secondary data disk (`/dev/sdb`, never your OS disk `/dev/sda`):
```bash
# --- Run on TARGET STORAGE NODES ---
# List all block devices to verify which disk is empty (e.g., /dev/sdb)
lsblk

# Option A: Create an LVM Volume Group for Cinder Block Storage (must be named "cinder-volumes")
sudo pvcreate /dev/sdb                  # Initialize /dev/sdb as an LVM Physical Volume
sudo vgcreate cinder-volumes /dev/sdb   # Create the Volume Group Cinder uses to carve VM disks
sudo vgs                                # Confirm "cinder-volumes" appears with free capacity

# Option B: For Ceph OSDs, leave the disk completely raw (no partitions or filesystems)
# sudo wipefs -a /dev/sdb               # Clears old partition signatures on a dedicated data disk
```

---

### B. Configure `multinode` Inventory & `/etc/kolla/globals.yml`

#### 1. Assign Server IPs in `multinode` & Test Connectivity
Edit `multinode` in your repository folder and place each server's management IP under `[control]` (3 nodes recommended for HA), `[network]`, `[compute]`, and `[storage]`, then test Ansible connectivity from your workstation:
```bash
# Activate the Python virtual environment so "ansible" and "kolla-ansible" commands are in your PATH
source venv/bin/activate

# Ping every server listed in "multinode" over SSH to verify keys, Python 3, and network reachability
ansible -i multinode all -m ping
```

#### 2. Configure Production Settings in `/etc/kolla/globals.yml`
In `/etc/kolla/globals.yml`, lines starting with **`#` are commented out, which means Kolla-Ansible uses its built-in default value** (nothing was changed from default—`#` does **not** automatically mean disabled).

* **Core Services Enabled by Default (`"yes"` even when commented with `#`):** `keystone`, `glance`, `placement`, `nova`, `neutron`, `heat`, `horizon`, `mariadb`, `rabbitmq`, `memcached`, and `fluentd` are all enabled automatically via `enable_openstack_core: "yes"`.
* **Optional Services Disabled by Default (`"no"` when commented with `#`):** Add-on services like `cinder`, `ceph`, `octavia`, `magnum`, `barbican`, `prometheus`, and `grafana` stay off unless you uncomment them and set `"yes"`.

```yaml
# ==============================================================================
# 1. Core Cluster & Network Settings (Must Be Explicitly Set)
# ==============================================================================
kolla_base_distro: "ubuntu"                         # Base Linux OS on rack nodes ("ubuntu" or "rocky")
openstack_release: "2026.2"                         # OpenStack version matching Kolla-Ansible 23.0.x
kolla_internal_vip_address: "<UNUSED_MGMT_VIP>"     # Unused Virtual IP on management subnet (floats between controllers)
network_interface: "ens3"                           # Management NIC (or "bond0") carrying internal API/DB traffic
neutron_external_interface: "ens4"                  # Dedicated unnumbered NIC bridged into Open vSwitch br-ex
enable_haproxy: "yes"                               # Keepalived + HAProxy load-balance APIs across multi-node controllers

# ==============================================================================
# 2. Core OpenStack Services — ENABLED BY DEFAULT (Commented "#" = Default "yes")
# ==============================================================================
# You do NOT need to uncomment these unless you want to disable one (e.g., enable_heat: "no"):
# enable_openstack_core: "yes"
# enable_keystone: "yes"
# enable_glance: "yes"
# enable_placement: "yes"
# enable_nova: "yes"
# enable_neutron: "yes"
# enable_heat: "yes"
# enable_horizon: "yes"
# enable_mariadb: "yes"
# enable_rabbitmq: "yes"
# enable_memcached: "yes"
# enable_fluentd: "yes"

# ==============================================================================
# 3. Optional Production Add-Ons — DISABLED BY DEFAULT (Uncomment to Enable)
# ==============================================================================
enable_cinder: "yes"                                # Enable Cinder persistent block storage service
enable_cinder_backend_lvm: "yes"                    # Use the "cinder-volumes" LVM group created in Part A
# enable_ceph: "yes"                                # Enable Ceph distributed storage backend
# enable_octavia: "yes"                             # Enable Load-Balancer-as-a-Service (requires Barbican)
# enable_barbican: "yes"                            # Enable Key/Certificate Manager
# enable_magnum: "yes"                              # Enable Kubernetes Cluster-as-a-Service (uses Heat)
# enable_prometheus: "yes"                          # Enable Prometheus metrics monitoring
# enable_grafana: "yes"                             # Enable Grafana dashboards
```

---

### C. Deploy & Sync Config Changes (Explained Step-by-Step)

Run these commands from your repository directory on the deployment workstation:

```bash
# 1. Activate the isolated Python virtual environment containing kolla-ansible
source venv/bin/activate

# 2. Bootstrap all target nodes listed in "multinode" (-i specifies the inventory file)
# Installs Docker Engine, Python Docker SDK, kernel modules, and creates the internal "kolla" user
kolla-ansible bootstrap-servers -i multinode

# 3. Run pre-deployment safety checks before touching running services
# Verifies free TCP ports, VIP availability, NIC names, disk space, and YAML syntax
kolla-ansible prechecks -i multinode

# 4. Pull OpenStack 2026.2 container images and start all configured services across the rack
kolla-ansible deploy -i multinode

# 5. Generate /etc/kolla/admin-openrc.sh and /etc/kolla/clouds.yaml on your workstation
# These files store your admin auth URL, username, and password so you can run "openstack" CLI commands
kolla-ansible post-deploy -i multinode
```

#### Day-2 Reconfiguration & Syncing Changes to GitHub
Whenever you edit `/etc/kolla/globals.yml` later (for example, enabling `enable_grafana: "yes"`):
```bash
# 1. Apply the updated /etc/kolla/globals.yml settings to the running OpenStack cluster without rebuilding everything
kolla-ansible reconfigure -i multinode

# 2. Copy the live /etc/kolla/globals.yml back into your local Git repository folder
cp /etc/kolla/globals.yml .

# 3. Stage the updated config and inventory files for Git tracking
git add globals.yml multinode

# 4. Save a local snapshot (commit) with a clear description of what changed
git commit -m "Update production globals.yml and multinode inventory"

# 5. Push your commit to GitHub
# "env -u ..." temporarily unsets VS Code's GUI credential helper variables so Git prompts cleanly in the terminal
env -u VSCODE_GIT_ASKPASS_MAIN -u VSCODE_GIT_ASKPASS_NODE -u GIT_ASKPASS git push
```

---

### D. Post-Deployment SSH & Access Hardening (Production Best Practices)

Key-based SSH is much safer than password login, but leaving unencrypted keys or `NOPASSWD: ALL` on personal accounts creates risk if a workstation is compromised. Once deployment finishes, apply these four hardening steps:

1. **Protect Your Workstation Private Key with a Passphrase (`ssh-agent`):**
   Adding a passphrase encrypts the private key file on disk; `ssh-agent` holds the unlocked key in RAM temporarily during your terminal session so you only type the passphrase once:
   ```bash
   # Generate a passphrase-protected production key (enter a strong passphrase when prompted)
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_prod

   # Start the background SSH agent and load your key into memory for this session
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519_prod
   ```
2. **Disable Password Logins over SSH on Every Rack Server:**
   Once key-based login is confirmed working, turn off SSH password authentication so attackers on the network cannot brute-force passwords:
   ```bash
   # Create a high-priority SSH config override (01- runs before Ubuntu's 50-cloud-init.conf)
   echo -e "PasswordAuthentication no\nPubkeyAuthentication yes" | sudo tee /etc/ssh/sshd_config.d/01-ssh-hardening.conf

   # Verify the active SSH daemon setting reports "passwordauthentication no" before reloading
   sudo sshd -T | grep -i passwordauthentication
   sudo systemctl reload ssh
   ```
3. **Restrict Port `22` to the Management Subnet / Bastion Host:**
   Add `ListenAddress <NODE_MGMT_IP>` to `/etc/ssh/sshd_config.d/01-ssh-hardening.conf` so `sshd` listens only on the internal management NIC, and use firewall/ACL rules to allow SSH port `22` exclusively from your bastion or deployment workstation IP.
4. **Scope `NOPASSWD` Sudo to Automation Accounts Only:**
   During `bootstrap-servers`, Kolla-Ansible creates a dedicated `kolla` user with an auto-generated SSH key (stored in `/etc/kolla/passwords.yml`) for day-2 playbooks. Remove `/etc/sudoers.d/net-admin` from personal engineer accounts after deployment so interactive administrative commands require a password.

   ### E. Post-Deployment Identity & Credential Management

During `kolla-ansible deploy`, Kolla creates a default bootstrap `admin` account using the random `keystone_admin_password` inside `/etc/kolla/passwords.yml`. In production, use that account only for initial setup, then create named admin accounts for engineers and lock down `passwords.yml`:

#### 1. Create a Personal Admin User (CLI or Horizon GUI)
After running `kolla-ansible post-deploy`, create your own admin account with a password you choose:

**Option A — Using the OpenStack CLI (Fastest):**
```bash
# 1. Load the generated bootstrap admin credentials
source /etc/kolla/admin-openrc.sh

# 2. Create a personal admin user (prompts securely for your chosen password)
openstack user create --domain default --password-prompt ram

# 3. Grant the "admin" role on the "admin" project to your new user
openstack role add --project admin --user ram admin

# 4. Verify your new user appears in Keystone
openstack user list
```

**Option B — Using the Horizon Web Dashboard:**
1. Print the initial bootstrap password once:
   ```bash
   grep '^keystone_admin_password:' /etc/kolla/passwords.yml
   ```
2. Sign in to Horizon (`http://<VIP_OR_NODE_IP>`) as `admin`.
3. Navigate to **Identity → Users → Create User**, enter your username (`ram`) and chosen password, select **Primary Project:** `admin`, assign **Role:** `admin`, and click **Create User**.
4. Log out of `admin` and sign back in with your personal account.

#### 2. Protect `/etc/kolla/passwords.yml` on the Deployment Workstation
Because `/etc/kolla/passwords.yml` holds internal database, RabbitMQ, and service passwords in plaintext, restrict file permissions or encrypt it with Ansible Vault:
```bash
# Restrict file permissions so only your workstation user can read or write it
chmod 600 /etc/kolla/passwords.yml

# (Optional) Encrypt passwords.yml with a master vault password for team sharing
# ansible-vault encrypt /etc/kolla/passwords.yml
# kolla-ansible reconfigure -i multinode --ask-vault-pass
```