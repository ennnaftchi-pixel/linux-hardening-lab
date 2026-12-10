# Linux Hardening Lab

A personal lab for learning Linux hardening by attacking and defending isolated virtual machines on a Fedora host.

---

## 1. Objective

### 1.1 Problem

Hardening guides list controls but rarely show what each one stops or how to verify it. This lab tests each control against a real attack and checks the result in the logs.

### 1.2 Goal

Repeat one cycle for every focus area: baseline, attack, observe, harden, verify.

### 1.3 Specific objectives

1. Build an isolated lab with one attacker and two targets.
2. Understand and configure SELinux.
3. Audit and harden the firewall (firewalld and nftables).
4. Manage privileges: sudo, SUID, capabilities, PAM, SSH.
5. Reduce the attack surface: systemd sandboxing, services, sysctl.
6. Detect attacks with auditd, journald, and AIDE.
7. Automate the hardening with Ansible.
8. Keep a journal of every step, including failures.

### 1.4 Users

- **Primary:** the author.
- **Secondary:** students and sysadmins who want a hands-on hardening lab.

---

## 2. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Three VMs (attacker, Fedora target, Debian target) run on an isolated network. |
| FR-02 | The VMs can reach each other on the lab network. |
| FR-03 | The VMs cannot reach the home LAN or the internet until the gateway stage. |
| FR-04 | The attacker can run reconnaissance tools against the targets. |
| FR-05 | Each target has a baseline audit report taken before hardening. |
| FR-06 | SELinux is enforcing on the Fedora target, with documented changes. |
| FR-07 | The firewall is audited with `nft list ruleset`. |
| FR-08 | At least one privilege escalation is exploited, then fixed. |
| FR-09 | Each attack has a matching detection entry. |
| FR-10 | VMs can be rebuilt from stored configuration. |
| FR-11 | Snapshots exist for each stage: baseline, audited, hardened. |

---

## 3. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Isolation | No forwarding to external networks unless the gateway stage is enabled. |
| NFR-02 | Reproducibility | A clean rebuild reaches the same state in one playbook run. |
| NFR-03 | Resources | Fits in 16 GB RAM and 512 GB disk. Kali: 4 GB, 2 vCPU. Each target: 2 GB, 2 vCPU. |
| NFR-04 | Traceability | Each change links to the attack that motivated it and the check that confirmed it. |
| NFR-05 | Documentation | One dated journal entry per day, including failures. |
| NFR-06 | Safety | Offensive tools run only against lab VMs. |
| NFR-07 | Integrity | Images are verified against published SHA256 checksums. |
| NFR-08 | Maintainability | All configuration is in Git, one directory per role. |

---

## 4. Architecture

### 4.1 Diagram

```mermaid
flowchart TB
    subgraph HOST["Fedora KDE host (KVM / libvirt, SELinux enforcing)"]
        subgraph LAB["lab-isolated 10.10.10.0/24 (no forward element)"]
            K["kali<br/>10.10.10.10<br/>attacker"]
            F["target-fedora<br/>10.10.10.20<br/>SELinux, firewalld, auditd"]
            D["target-debian<br/>10.10.10.30<br/>AppArmor, nftables, AIDE"]
        end
        MGMT["Management path<br/>(host to guests only)"]
    end

    INET["Internet / home LAN"]
    GW["Gateway VM 10.10.10.1<br/>Day 8, optional"]
    EGRESS["lab-egress network<br/>Day 8, optional"]

    K -- "scan / attack" --> F
    K -- "scan / attack" --> D
    F -. "logs" .-> MGMT
    D -. "logs" .-> MGMT
    LAB -. "no route" .-> INET
    LAB -.-> GW
    GW -.-> EGRESS

    classDef planned stroke-dasharray:5 5
    class GW,EGRESS planned
```

### 4.2 Components

| Component | Role | Details |
|---|---|---|
| Fedora host | Hypervisor | KVM, libvirt, virt-manager, virsh. Runs no lab services. |
| lab-isolated | Virtual network | libvirt network, static addresses, no forwarding. |
| kali | Attacker | Official Kali QEMU image. nmap, hydra, linpeas. |
| target-fedora | Target (RHEL family) | Fedora Cloud image, cloud-init. SELinux, firewalld, auditd, OpenSCAP. |
| target-debian | Target (comparison) | Debian genericcloud image, cloud-init. AppArmor, nftables, Lynis, AIDE. |
| gateway (optional) | Egress control | Built on Day 8 with nftables. |
| Git repository | Source of truth | Infrastructure, playbooks, assessments, journal. |

---

## 5. Key Mechanisms

- **KVM:** guests run directly on the host kernel using CPU virtualization.
- **Isolated network:** libvirt network with no NAT or forwarding.
- **SELinux:** the kernel checks each access against policy labels, even when file permissions allow it.
- **nftables:** firewalld and iptables compile to nftables. The live ruleset is what gets audited.
- **Privilege boundaries:** sudo policy, SUID bits, capabilities, PAM limits, key-only SSH.
- **systemd sandboxing:** directives such as `ProtectSystem`, `NoNewPrivileges`, `PrivateTmp`.
- **auditd and AIDE:** system call and file change records, plus file hash baselines.
- **Snapshots:** saved disk state at each stage, for rollback and comparison.

---

## 6. Technical Choices

### 6.1 Technologies

| Choice | Alternatives | Reason |
|---|---|---|
| KVM and libvirt | VirtualBox, VMware | Native to Fedora, with snapshots and isolated networks. |
| Fedora and RHEL-family target | Ubuntu | SELinux is enforcing by default there. |
| Debian target | Second Fedora VM | Compares AppArmor and nftables with SELinux and firewalld. |
| Official Kali image | Manual Kali install | Maintained and ready to import. |
| Cloud images + cloud-init | ISO installs | A rebuild takes minutes. |
| OpenSCAP + SCAP Security Guide | Manual checklists | Repeatable results mapped to CIS and STIG. |
| Lynis | OpenSCAP only | Second opinion on the Debian target. |
| nftables as ground truth | `iptables` output | On current Fedora, `iptables` is a compatibility layer. |
| Ansible | Shell scripts, Puppet, Chef | Agentless, readable, idempotent. |
| Bash, basic Python | Other languages | Bash runs the hardening. Ansible is written in Python. |
| Git and GitHub | Local files | Version history and rollback. |

### 6.2 Problems

Logged in the journal as they happen. Expected early issues:

- Virtualization disabled in firmware.
- libvirt default network created with NAT forwarding.
- SELinux blocking image access from a non-standard path.
- Memory pressure with three VMs running.

### 6.3 Out of scope

- Kernel exploit development.
- Hardware and physical attacks.
- Anything outside the lab network.
- Cloud providers (AWS, Azure).
- Windows targets.
- Containers and Kubernetes.

---

## 7. DevOps Workflow

### 7.1 Repository layout

```
linux-hardening-lab/
├── README.md
├── infra/        # libvirt XML, cloud-init, Kickstart
├── ansible/      # one role per focus area
├── assessments/  # dated OpenSCAP, Lynis, systemd-analyze reports
├── attacks/      # one note per technique: attack, log evidence, fix
├── docs/         # architecture and daily journal
└── tests/        # verification scripts and expected results
```

One branch per day or topic (for example `day-05-selinux`). Merge to `main` when a stage is complete. Tag the final state.

### 7.2 CI checks (GitHub Actions)

On each push and pull request:

1. `yamllint` and `ansible-lint`.
2. `ansible-playbook --syntax-check`.
3. `shellcheck` on all Bash scripts.

The pipeline does not touch the lab.

### 7.3 CI security

- No secrets in the repository.
- Pinned dependency versions.
- `permissions: contents: read` in workflows.
- Image checksums stored and verified.
- No attack tools in the pipeline.

---

## 8. Planning

### 8.1 PERT network

Each circle is an event, with its earliest (ES) and latest (LS) event time. Each arrow is a task with its letter and duration. Dashed arrows are buffers. All tasks have zero slack.

![PERT network](pert.svg)

### 8.2 Schedule

Start: Thursday 10 December 2026. End: 29 December 2026. Slack is zero on every task, so the buffers are the only float.

| Task | Days | Dates |
|---|---|---|
| Architecture and repo | 1 | 10 Dec |
| Host setup and network | 1 | 11 Dec |
| Build VMs and snapshots | 1 | 12 Dec |
| Baseline audits | 1 | 13 Dec |
| Reconnaissance from Kali | 1 | 14 Dec |
| SELinux fundamentals | 1 | 15 Dec |
| Breaking and fixing a service | 1 | 16 Dec |
| Firewall audit and checkpoint | 1 | 17 Dec |
| Gateway and egress filtering | 1 | 18 Dec |
| Buffer B8 | 1 | 19 Dec |
| Privilege controls | 1 | 20 Dec |
| Privilege escalation exercise | 1 | 21 Dec |
| Attack surface reduction | 1 | 22 Dec |
| Detection rules and AIDE | 1 | 23 Dec |
| Ansible: 5 roles and rebuild test | 3 | 24 to 26 Dec |
| Buffer B13 | 2 | 27 to 28 Dec |
| Final assessment and report | 1 | 29 Dec |

### 8.3 Buffer rules

- **B8:** only for Day 8 overruns. Unused time moves to B13.
- **B13:** only for Ansible work.
- **Both used up:** cut optional Day 11 scope before touching Days 12 to 14.

---

## 9. UML Diagrams

### 9.1 Use cases

```mermaid
flowchart LR
    L(["Learner"])

    subgraph SYS["Linux Hardening Lab"]
        UC1(["Provision lab"])
        UC2(["Snapshot and restore VM"])
        UC3(["Run baseline audit"])
        UC4(["Reconnaissance"])
        UC5(["Exploit misconfiguration"])
        UC6(["Inspect denials and counters"])
        UC7(["Apply hardening control"])
        UC8(["Verify control"])
        UC9(["Review detection evidence"])
        UC10(["Rebuild target from code"])
        UC11(["Final assessment"])
    end

    L --- UC1
    L --- UC2
    L --- UC3
    L --- UC4
    L --- UC5
    L --- UC6
    L --- UC7
    L --- UC8
    L --- UC9
    L --- UC10
    L --- UC11

    UC7 -- "includes" --> UC8
    UC5 -. "extends" .-> UC4
    UC10 -- "includes" --> UC1
```

### 9.2 Class diagram

```mermaid
classDiagram
    class Lab {
        +String name
        +String hostSpec
    }
    class Network {
        +String name
        +String cidr
        +String forwardingMode
    }
    class VM {
        +String name
        +String role
        +String ipAddress
        +int ramGB
        +int vcpu
        +String os
    }
    class Snapshot {
        +String name
        +String stage
        +Date createdAt
    }
    class Control {
        +String id
        +String focusArea
        +String status
    }
    class Finding {
        +String source
        +String severity
        +String status
    }
    class Attack {
        +String name
        +String technique
        +String expectedLogEvidence
    }
    class DetectionRule {
        +String name
        +String logSource
        +String ruleText
    }

    Lab "1" *-- "1..*" Network : contains
    Lab "1" *-- "1..*" VM : contains
    VM "1" *-- "0..*" Snapshot : has
    Finding "*" --> "1" VM : refers to
    Finding "*" --> "1" Control : refers to
    Attack "*" --> "1" VM : targets
    DetectionRule "*" --> "1" Attack : covers
    Control "1" --> "1..*" Attack : verified by
    Control "1" --> "1..*" Finding : verified by
```

### 9.3 Learning loop

```mermaid
sequenceDiagram
    actor L as Learner
    participant K as Kali VM
    participant T as Target VM
    participant J as Journal

    L->>T: Snapshot "baseline"
    L->>T: Audit, save to assessments/
    K->>T: Scan or attack
    T-->>K: Response
    L->>T: Check logs
    L->>T: Apply one change
    L->>T: Snapshot "hardened"
    K->>T: Repeat attack
    T-->>K: Response
    L->>T: Re-audit, compare
    L->>J: Record result
```

### 9.4 Rebuild (Day 13)

```mermaid
sequenceDiagram
    actor L as Learner
    participant H as Host
    participant T as Target VM
    participant A as Ansible

    L->>H: Destroy target
    L->>H: Recreate from cloud-init
    H->>T: Boot
    L->>A: Run playbook
    A->>T: Apply roles
    L->>A: Run again
    A-->>L: Zero changes
    L->>T: Audit, compare with final
```

---

## 10. Tests

| Test | Method | Expected |
|---|---|---|
| Virtualization | `virt-host-validate` | All checks pass. |
| Isolation | Kali pings 8.8.8.8 | No reply. |
| Connectivity | Kali pings both targets | Replies from both. |
| Image integrity | Compare SHA256 | Match. |
| Baseline audit | OpenSCAP on Fedora target | Report with score. |
| Port exposure | nmap before and after | Only intended ports open. |
| SELinux | `getenforce`, test denial | Enforcing, denial in `ausearch`. |
| Privileges | linpeas as low-privilege user | Each path closed after fix. |
| Attack surface | `systemd-analyze security` | Scores lower after sandboxing. |
| Detection | Re-run attacks, search logs | Each attack has a log entry. |
| Reproducibility | Rebuild and run playbook | Matches final assessment. |
| Idempotency | Run playbook twice | Second run: zero changes. |
| CI | ansible-lint, yamllint, shellcheck | All pass. |

---

## 11. Future Work

- Second network segment with firewall policy between segments.
- Windows target.
- Lightweight log collector with alert rules.
- Container hardening with Podman and SELinux labels.
- Cloud VM under a separate threat model.

---

## 12. Conclusion

The lab turns Linux hardening into a cycle of evidence. Each control is tested against an attack, checked in the logs, and verified after the fix. The output is a rebuildable environment, attack and defense notes, and a record of what failed.

---

## Bibliography

- CIS. *CIS Benchmarks*. https://www.cisecurity.org/cis-benchmarks
- DISA. *STIGs*. https://public.cyber.mil/stigs/
- ComplianceAsCode. *SCAP Security Guide*. https://github.com/ComplianceAsCode/content
- Red Hat. *Using SELinux*, RHEL 9. https://docs.redhat.com
- Fedora Project. *Fedora Documentation*. https://docs.fedoraproject.org
- Netfilter. *nftables wiki*. https://wiki.nftables.org
- firewalld. *Documentation*. https://firewalld.org/documentation/
- libvirt. *Documentation*. https://libvirt.org/docs.html
- Kali Linux. *Documentation*. https://www.kali.org/docs/
- Debian. *Documentation*. https://www.debian.org/doc/
- systemd. *systemd.exec(5)*. https://www.freedesktop.org/software/systemd/man/systemd.exec.html
- Ansible. *Documentation*. https://docs.ansible.com
- Rosen, R. *Linux Kernel Networking*. Apress.
- MITRE. *ATT&CK*. https://attack.mitre.org
- Lynis. *Documentation*. https://cisofy.com/lynis/
