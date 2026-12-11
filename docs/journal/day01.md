# Day 1 — Host setup and network

## What I did
- Confirmed Fedora 45, kvm_intel module loaded, VT-x present (lscpu).
- Installed the `@virtualization` package group (qemu-kvm, libvirt, virt-manager).
- Enabled and started `libvirtd` (`systemctl enable --now libvirtd`).
- Added user `ennnaftchi` to the `libvirt` group with `usermod -aG libvirt $USER`, then logged out and back in so the group took effect (`groups | grep libvirt` confirms).
- Created `infra/lab-isolated.xml` with **no `<forward>` element**, so libvirt treats it as an isolated network.
- Ran `virsh net-define`, `net-start`, and `net-autostart lab-isolated`.
- Verified with `net-list --all` (active, autostart), `net-dumpxml` (no forward element), and `ip addr show virbr-lab` (10.10.10.1/24).

## What failed and why
- Nothing failed during install or network definition.
- Observation: the `@virtualization` group also installs and activates libvirt's `default` network, which has NAT forwarding. It was left defined but was stopped and its autostart disabled (`virsh net-destroy default`, `virsh net-autostart --disable default`) so that no VM can be attached to it by accident and reach the home LAN or internet. This protects README NFR-01 and the lab safety rule.

## What I fixed
- Stopped and disabled autostart on the `default` NAT network to remove the risk of accidental internet access from a lab VM.
- Confirmed the isolated network still has no `<forward>` element after the change.

## One question I still have
- On Day 2, when I attach each VM's NIC in virt-manager, how do I verify from inside the guest that it is on `lab-isolated` and not on some other network? (Planned answer: check the guest's IP is in 10.10.10.0/24 and that `ping 8.8.8.8` fails.)
