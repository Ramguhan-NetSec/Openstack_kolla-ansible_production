# VMware Workstation Single-Node Lab Setup (`all-in-one`)

Before deploying OpenStack 2026.2 (Hibiscus) onto physical rack servers, this single-node VMware Workstation virtual machine (`openstack-aio`) serves as an incremental testbed to validate core services first and enable optional services (Cinder, Heat, Octavia) one by one.

---

## 1. VMware Virtual Hardware Specifications & Rationale

| Resource | Configured Value | Why This Setting Is Required |
| :--- | :--- | :--- |
| **Guest OS** | Ubuntu Server 24.04.5 LTS | Matches `kolla_base_distro: "ubuntu"` and provides modern kernel/Open vSwitch support for OpenStack 2026.2. |
| **Hostname / User** | `openstack-aio` / `net-admin` | Hostname registers cleanly in Nova hypervisor and service lists; `net-admin` acts as the Ansible deployment user. |
| **Memory (RAM)** | `16 GB` | The OpenStack control plane (MariaDB, RabbitMQ, Keystone, Glance, Placement, Nova, Neutron, Horizon) plus test guest VMs require 12–16 GB RAM to avoid out-of-memory kills. |
| **Processors** | `6` vCPUs (`2` sockets × `3` cores) | Provides sufficient concurrency for containerized API workers and nested VMs without oversubscribing the host CPU. |
| **Virtualization Engine** | `Virtualize Intel VT-x/EPT or AMD-V/RVI` | Exposes `/dev/kvm` inside the guest VM so Nova runs instances with hardware acceleration instead of slow pure-software QEMU emulation. |
| **Hard Disk 1 (`/dev/sda`)** | `80 GB` (Thin/Dynamic) | Stores the Ubuntu OS, Docker engine, and multi-gigabyte OpenStack container images. |
| **Hard Disk 2 (`/dev/sdb`)** | `20 GB` (Raw, unformatted) | Kept completely untouched during OS installation so it can be converted into a `cinder-volumes` LVM group when testing Cinder block storage later. |
| **Network Adapter 1 (`ens33`)** | **NAT** (`172.16.128.149/24`) | Primary management, SSH, internal VIP, and internet interface (`network_interface` in `globals.yml`). |
| **Network Adapter 2 (`ens34`)** | **Bridged** (`DOWN` / Unnumbered) | Dedicated provider/external interface (`neutron_external_interface` in `globals.yml`). Must remain without an IP address because Open vSwitch (`br-ex`) takes exclusive Layer 2 ownership of this NIC—using only one NIC would cut off SSH access during deployment. |

---

## 2. Ubuntu 24.04.5 Server Installation Decisions

During the text-mode OS installation, four specific choices were made to prevent deployment failures:

1. **Dual-NIC Configuration (`ens33` DHCP, `ens34` Disabled):**
   * `ens33` was enabled with IPv4 (`172.16.128.149/24`) so the VM can reach package repositories and accept SSH connections from the deployment workstation.
   * `ens34` was explicitly left **disabled / unconfigured** with no IP address so Neutron's external bridge (`br-ex`) can bind directly to it without IP conflicts.
2. **Non-LVM Root Partition (`/dev/sda` Full `80 GB`):**
   * Unchecked **Set up this disk as an LVM group** during Guided Storage setup. By default, Ubuntu Server caps LVM root volumes at ~50% of the disk (~39 GB), which fills up quickly when pulling OpenStack container images. Formatting `/dev/sda` directly gives `/` the full `~80 GB`.
   * Left `/dev/sdb` (`20 GB`) unpartitioned for future Cinder LVM testing.
3. **OpenSSH Server Enabled:**
   * Checked **Install OpenSSH server** so Kolla-Ansible can execute playbooks remotely over SSH from the workstation.
4. **Featured Server Snaps Left Unchecked:**
   * Skipped all snap packages (such as `keepalived` and `prometheus`) so host-level daemons do not bind to TCP ports required by Kolla-Ansible's Docker containers.

---

## 3. Post-Install Verification Commands (Inside `openstack-aio`)

After first boot, verify network interfaces, storage layout, and KVM support inside the VM:

```bash
# 1. Verify ens33 has an IP on 172.16.128.0/24 and ens34 is DOWN with no IP address
ip -br a

# 2. Verify /dev/sda (80G) is mounted on "/" and /dev/sdb (20G) is completely free
lsblk

# 3. Verify nested hardware virtualization (/dev/kvm) is exposed inside the VM
ls -l /dev/kvm

# 4. Grant passwordless sudo to net-admin (required for automated Ansible execution)
echo "$USER ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/$USER
```