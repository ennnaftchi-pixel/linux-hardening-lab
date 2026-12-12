# Day 2 — Build VMs and baseline snapshots

## Goal
Build three isolated VMs (kali, target-fedora, target-debian) on lab-isolated
(10.10.10.0/24), verify isolation from inside each guest, and snapshot the
pre-hardening baseline.

## What I did

### Images
- Verified image checksums before use:
  - Kali: `sha256sum -c SHA256SUMS --ignore-missing` -> `kali-linux-2026.3-qemu-amd64.7z: OK`
  - Debian 13 genericcloud: `sha512sum -c SHA512SUMS` -> `OK`
  - Fedora Cloud 45 qcow2: `sha256sum` -> `50bdc5e70f6a24f540932d15411c1c6ae9fcfa40fb990d876d83c5cc823b2ad0`, matches the published CHECKSUM file
- Extracted the Kali `.7z` with `7z x` and deleted the archive to save space.
- Kept the original downloaded images pristine; made working copies:
  - `target-fedora.qcow2`, `target-debian.qcow2`, `kali.qcow2`

### cloud-init (targets only)
- Wrote `infra/cloud-init/fedora/user-data` and `meta-data`, and
  `infra/cloud-init/debian/user-data` and `meta-data`.
- Fedora static IP via `nmcli`; Debian static IP via `write_files` of a
  systemd-networkd `.network` file (the initial `runcmd` heredoc was wrong —
  `runcmd` is a YAML argv list, not a shell).
- Generated the SHA-512 password hash with `read -s` + `openssl passwd -6`,
  never echoing the plaintext. Stored only the hash in `user-data`.
- Built seed ISOs with `cloud-localds`. The `.iso` files are intentionally
  excluded by `.gitignore`; the `user-data` and `meta-data` text files are
  committed.

### VM creation
- Initially failed with `Cannot access storage file ... Permission denied (as
  uid:107)`. Cause: the `qemu` user could not traverse `/home/ennnaftchi`.
  Fixed with ACLs:
  `setfacl -m u:qemu:x` on every path component, `rw` on the `.qcow2` disks,
  `r` on the seed ISOs. Verified `sudo -u qemu test -r` returns OK.
- `--os-variant kali-linux` was rejected (`Unknown OS name`). Fixed by using
  `--os-variant debian12`.
- Created all three domains with `virt-install --import`, each hardcoded to
  `--network network=lab-isolated` (no `--network default`).

### Static IPs (inside each guest)
- `target-fedora`: `nmcli connection modify "cloud-init enp1s0" ...`
- `target-debian`: `systemd-networkd` file `10-lab.network` from cloud-init.
- `kali`: `nmcli connection modify "Wired connection 1" ...`

### Isolation proof (inside each guest, with `hostname` checked first)
| VM | hostname | IP | ping 8.8.8.8 |
|---|---|---|---|
| target-fedora | target-fedora.lab | 10.10.10.20/24 | 100% packet loss |
| target-debian | target-debian | 10.10.10.30/24 | 100% packet loss |
| kali | kali | 10.10.10.10/24 | 100% packet loss |

- From Kali: `ping -c 2 10.10.10.20` -> 2 received (reaches target-fedora).

### Baseline snapshots
- `virsh snapshot-create-as <vm> baseline-<vm> --disk-only --atomic` for each.
- `virsh snapshot-list target-fedora|target-debian|kali` shows
  `baseline-*`, state `disk-snapshot`, created 2026-12-12 11:21:10.

## What failed and why

1. **Permission denied on disk images (uid:107).** The `qemu` user could not
   enter `/home/ennnaftchi`, so libvirt could not open the `.qcow2`. This is a
   host path-permission issue, not a VM issue.
2. **`--os-variant kali-linux` rejected.** libosinfo has no Kali entry. Not a
   bug in our setup — just the wrong name.
3. **Fedora cloud-init failed: `cloud-init-main.service` in `error` state.**
   `nmcli` was told to edit `Wired connection 1`, but the actual connection name
   in the Fedora cloud image is `cloud-init enp1s0`. Both `nmcli` calls failed,
   so the guest got DHCP `.108` instead of `.20`, and cloud-init reported
   `Runparts: 1 failures`. The hostname warnings in the log (`Failed to set the
   hostname to target-fedora`) were benign, caused by `manage_etc_hosts`.
4. **`kali` and `target-fedora` powered themselves off.** libvirt `on_poweroff`
   is `destroy`, and killing the terminal that held `virsh console` sent SIGTERM
   to QEMU (`kali.log`: `terminating on signal 15 from pid 1`,
   `reason=shutdown`). The VM disks were fine (`qemu-img info` showed
   `corrupt: false`).
5. **Kali console was silent — no `kali login:` prompt.** The Kali QEMU image
   does not run a serial getty on `ttyS0`, so `--graphics none --console serial`
   produced a connected-but-silent console. Because no one could log in, the
   guest also stayed on DHCP `.160`, unreachable from the host. This is the
   biggest time sink of the day.
6. **Host serial-getty accidentally enabled.** Ran
   `sudo systemctl enable --now serial-getty@ttyS0.service` on the host because
   the prompt was misread (`ennnaftchi@ennnaftchi:...` vs `kali@kali:...`).
   Immediately reverted with `disable --now`, confirmed `inactive (dead)`.
7. **Misread host output as VM output.** `ip -4 addr` and `ping 8.8.8.8` were run
   on the host (they showed `wlo1` on the home LAN and a real internet ping) and
   briefly treated as isolation evidence. It was not — the test is only valid
   when `hostname` returns the VM name.

## What I fixed

- **ACL fix** for the `qemu` user on the image paths and seed ISOs.
- **`--os-variant debian12`** for Kali (Kali is Debian-derived).
- **Fedora cloud-init:** corrected `user-data` to `cloud-init enp1s0`, rebuilt
  `fedora-seed.iso`, applied the corrected `nmcli` commands inside the running
  VM to reach `10.10.10.20/24`, and changed the password in-VM. The running VM
  was not reset with `cloud-init clean` because that would revert the password;
  the corrected `user-data` will take effect on the Day 13 rebuild.
- **Clean shutdown habit:** use `virsh shutdown <vm>` or `Ctrl+]` to exit the
  console, never kill the terminal. From now on, `virsh console` runs in a
  separate terminal tab (or use `virt-manager`).
- **Kali console:** `virsh destroy kali` + `virsh undefine kali --keep-nvram`
  (the disk `kali.qcow2` is preserved by `undefine`), then recreated with
  `--graphics spice --video qxl` and opened it in `virt-manager`. This is the
  working path for the Kali QEMU image.
- **Host serial-getty:** reverted with
  `sudo systemctl disable --now serial-getty@ttyS0.service`, confirmed
  `inactive (dead)`.
- **Host-vs-guest check:** always run `hostname` inside a console before trusting
  any IP/ping output.
- **`virsh snapshot-list` syntax:** `--all` and `--tree` are not accepted on
  `snapshot-list` without a domain; `virsh snapshot-list <vm>` per VM works.

## How hard it was

This was the hardest day so far, and it was not because of the VM creation
itself. The actual VM build was five commands. The hard part was that **four
different classes of problem stacked on top of each other and each one hid the
next**:

- a host-permission problem (`qemu` cannot traverse `/home`),
- a naming problem (`nmcli` connection name is not what the example says),
- a console-transport problem (Kali QEMU image has no serial getty),
- and a lifecycle problem (closing a terminal can power off a VM).

I also made two process mistakes that I have to own: I ran a host `systemctl`
command thinking I was inside Kali, and I ran `ip addr`/`ping` on the host and
treated the output as if it came from a VM. Both are preventable by checking the
prompt and `hostname` first.

The lesson I am taking forward: **a test is only valid if you have verified the
machine it ran on.** And a `virsh console` session is not a safe way to interact
with a VM you want to keep running — the VM keeps running, but the console
process is fragile. `virt-manager` is the right tool for the Kali image, and a
separate terminal tab is the right tool for the Fedora/Debian targets.

## Evidence to attach later (Day 3 onwards)
- `virsh snapshot-list <vm>` for each VM: baseline-* state `disk-snapshot`.
- The isolation table above.
- `cloud-init status --long` on target-fedora (will be re-run on Day 13 after
  the `nmcli` fix, to show `done` instead of `error`).

## One question I still have
- On Day 13, when I rebuild `target-fedora` from `infra/cloud-init/fedora/user-data`,
  will the corrected `cloud-init enp1s0` be picked up, or does the connection
  name itself depend on the MAC address assigned by libvirt and change between
  rebuilds? I need to verify this before claiming the rebuild is reproducible.
