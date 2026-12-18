# Architecture

This lab runs two Red Hat Enterprise Linux (RHEL) 9.9 virtual machines in VirtualBox on a MacBook. `srv-01` is the server that will be hardened to the CIS Benchmark. `ctl-01` will later run Ansible to rebuild `srv-01` automatically.

This document describes the lab as it is built today. Work that hasn't been done yet is listed separately under **Planned changes**.

*Last updated: 2026-12-17 (end of Phase 2)*

## At a glance

| Item | Value |
|---|---|
| Host | MacBook (Apple silicon, 18 GB RAM) |
| Hypervisor | Oracle VirtualBox 7 |
| Operating system | RHEL 9.9 for ARM64, Minimal Install |
| Install media | RHEL 9.9 ARM64 boot ISO (network install) |
| Lab network | VirtualBox NAT Network `hlo-net`, `192.168.50.0/24` |
| Admin access | SSH from the Mac through VirtualBox port forwarding |

## Virtual machines

| VM | Purpose | vCPU | RAM | Disk | Status |
|---|---|---|---|---|---|
| `srv-01` | Server to be hardened and scanned | 2 | 2 GB | 30 GB | Installed, registered, updated |
| `ctl-01` | Future Ansible control node | 2 | 2 GB | 20 GB | Installed, registered, updated |

Both VMs were installed the same way:

- **Minimal Install.** Only the core OS, with no desktop or extra services. Fewer packages means less to attack and patch.
- **Registered with Red Hat.** Registration is required to download RHEL packages and security updates.
- **Root account disabled.** Administration is done through a named user, `admin`, in the `wheel` group, which grants `sudo`. Every privileged command is tied to a user and logged.

## Network

### Layout

The VMs sit on a private virtual network inside the Mac. VirtualBox NAT (network address translation) lets them reach the internet, but nothing outside the Mac can connect to them.

| Address | Device | How it's assigned |
|---|---|---|
| `192.168.50.0/24` | Lab network `hlo-net` | Created in VirtualBox |
| `192.168.50.1` | Gateway, provided by VirtualBox | Automatic |
| `192.168.50.4` | `srv-01` (current) | DHCP, temporary until Phase 3 |
| DHCP address | `ctl-01` (current) | DHCP, temporary until Phase 3 |

### Traffic flows

| Direction | Path | Used for |
|---|---|---|
| Outbound | VM → VirtualBox NAT → internet → Red Hat package servers | Installing packages and updates with `dnf` |
| Inbound | Mac `127.0.0.1:2222` → VirtualBox port forward → `srv-01` port 22 | SSH from the Mac to `srv-01` |
| Inbound | Mac `127.0.0.1:2210` → VirtualBox port forward → `ctl-01` port 22 | SSH from the Mac to `ctl-01` |

**Why port forwards are needed:** NAT blocks incoming connections, including from the Mac itself. Each port forward is a single, deliberate exception: VirtualBox sends connections on a Mac port to SSH on one VM. The forwards are bound to `127.0.0.1` (the Mac's address for itself), so only the Mac can use them, not other devices on the home network.

## Storage (`srv-01`)

| Mount point | Size | Type | Purpose |
|---|---|---|---|
| `/boot/efi` | 600 MB | Partition | UEFI boot files (required on ARM) |
| `/boot` | 1 GB | Partition | Kernel and boot loader files |
| `/` | 25.6 GB | LVM logical volume | Operating system and all data |
| swap | 3 GB | LVM logical volume | Overflow memory |

## Design decisions

| Decision | Choice | Reason |
|---|---|---|
| Install media | Boot ISO instead of DVD ISO | About 1 GB instead of about 10 GB. The VMs need internet for updates either way. The trade-off is that every install, including rebuilds, needs internet access and Red Hat registration. |
| Lab network | `192.168.50.0/24` | A private address range that doesn't overlap the home network (`192.168.12.0/24`) or VirtualBox's default networks. Overlapping ranges would make the Mac send traffic to the wrong place. |
| Network type | VirtualBox NAT Network | Both VMs can reach each other and the internet, while staying hidden from the home network. Plain NAT would isolate each VM from the other. |
| Disk layout | `/` and swap only, no separate `/home`, `/var` or `/var/log` | Separate partitions for those directories are CIS **Level 2** rules, outside this project's Level 1 scope. The one Level 1 rule, for `/tmp`, will be met by mounting `/tmp` as tmpfs during hardening. |
| Admin access | Named `admin` user with sudo, root disabled | No shared root login. Actions are traceable to a user. Required by CIS. |

## Planned changes

| Phase | Change | Reason |
|---|---|---|
| 3 | Static IPs: `ctl-01` = `192.168.50.10`, `srv-01` = `192.168.50.20` | Servers need addresses that don't change, so SSH and Ansible always find them |
| 3 | Set hostnames, add both VMs to `/etc/hosts` | Reach each VM by name instead of IP |
| 3 | Turn off DHCP on `hlo-net` | Prevents DHCP from handing out an address that conflicts with a static IP |
| 3 | Update both port forwards to the new static IPs | The forwards must point at each VM's current address |
| 4 | SSH key-only login, no passwords | Keys can't be guessed like passwords. Required by CIS. |
| 10 | Ansible on `ctl-01` rebuilds `srv-01` from scratch | Proves the hardening is repeatable |
