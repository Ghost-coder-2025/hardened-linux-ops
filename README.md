# Hardened Linux Operations Environment

A RHEL 9 server built from a clean install, hardened to the **CIS Red Hat Enterprise Linux 9 Benchmark (v3.0.1), Level 1 – Server**, verified with OpenSCAP compliance scans, and automated with Ansible so it can be rebuilt the same way every time.

## Goals

| Goal | Evidence |
|---|---|
| Build and harden a RHEL 9.9 server to CIS Level 1 – Server | Verification check for each hardening area |
| Prove it with compliance scans | OpenSCAP reports before and after, plus documented exceptions |
| Automate it | Ansible playbook that rebuilds the server from scratch, with a second run showing no changes |

## Lab

| Machine | Role | IP |
|---|---|---|
| MacBook (Apple silicon) | Admin workstation: VS Code, Git, SSH | Host |
| `srv-01` | Server being hardened | `192.168.50.20` |
| `ctl-01` | Ansible control node | `192.168.50.10` |

Both VMs run RHEL 9.9 (ARM64) in VirtualBox on a private NAT network (`192.168.50.0/24`). See [docs/architecture.md](docs/architecture.md) for the network, traffic flows and design decisions.

## Progress

| Phase | Area | Status |
|---|---|---|
| 1 | Prep: install media, repo, lab network | Done |
| 2 | Build the VMs: install, register, update | Done |
| 3 | Network and naming: static IPs, hostnames | In progress |
| 4 | Admin accounts and SSH: key-only access | Planned |
| 5 | Firewall | Planned |
| 6 | SELinux | Planned |
| 7 | Patching and services | Planned |
| 8 | Logging, auditing and time | Planned |
| 9 | Compliance scan and exceptions | Planned |
| 10 | Automate with Ansible | Planned |

## Repository layout

```
hardened-linux-ops/
  README.md
  docs/
    architecture.md
```

Planned additions: `docs/runbooks/` (operational procedures), `docs/exceptions.md` (CIS rules not applied and why), `configs/` (hardening config files), `scans/` (OpenSCAP reports) and `ansible/` (inventory and playbooks).

## Tools

RHEL 9.9 · VirtualBox · SSH · firewalld · SELinux · auditd · OpenSCAP · Ansible · Git

## Notes

- No passwords, keys or Red Hat credentials are stored in this repository.
- The CIS Benchmark PDF is licensed by CIS and is not included. Rules are referenced by number and title.
