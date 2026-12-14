# Day 3 — Baseline audits

## Goal
Capture a pre-hardening audit baseline of both targets: OpenSCAP on
target-fedora, Lynis on target-debian. Save the reports in `assessments/`.

## Prerequisite
Day 2 closed: three VMs running, baselines snapshotted, isolation proven.

## Temporary network exception (documented deliberately)
- To install the audit tools I attached a NAT NIC (`default` network) to
  target-fedora and target-debian, one at a time, with:
  `virsh attach-interface <vm> network default --model virtio --live --config`
- This is a deliberate, temporary exception to isolation. It is documented
  here and reverted at the end of the day.

## What I did

### target-fedora
- Attached NAT NIC (`enp7s0`, DHCP 192.168.122.196).
- Default route conflict: isolated default (metric 0 / none) beat the NAT
  default (metric 101), so `ping 8.8.8.8` returned `Destination Port Unreachable`
  from `10.10.10.1`. Fixed with
  `nmcli connection modify "Wired connection 1" ipv4.route-metric 50` and
  `nmcli connection up "Wired connection 1"`; the NAT default then showed
  `metric 50` and `ping 8.8.8.8` succeeded.
- `sudo dnf install -y openscap-scanner scap-security-guide`
  (14 packages, 810 MiB; GPG key 0xF577861E imported).
- Datastream: `/usr/share/xml/scap/ssg/content/ssg-fedora-ds.xml`.
- Profile: `xccdf_org.ssgproject.content_profile_cis`.
- Ran:
  `sudo oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_cis --results /home/labadmin/assessments/fedora-baseline-results.xml --report /home/labadmin/assessments/fedora-baseline-report.html /usr/share/xml/scap/ssg/content/ssg-fedora-ds.xml`
- Ran `sudo systemd-analyze security --no-pager > /home/labadmin/assessments/systemd-analyze-target-fedora.txt`.

### target-debian
- Attached NAT NIC (`enp7s0`).
- Debian cloud image uses systemd-networkd, not NetworkManager — `nmcli` does
  not exist. The original cloud-init file `/etc/systemd/network/10-lab.network`
  had `Name=en*`, which matched both NICs and gave `enp7s0` the isolated IP.
  Rewrote the two files:
  - `10-lab.network`: `[Match] Name=enp1s0`,
    `[Network] Address=10.10.10.30/24`, `DNS=10.10.10.1`,
    `[Route] Gateway=10.10.10.1 Metric=100` (the metric-0 default from
    `Gateway=` in `[Network]` was removed so the isolated default no longer wins).
  - `20-nat.network`: `[Match] Name=enp7s0`, `[Network] DHCP=yes`,
    `[DHCPv4] RouteMetric=50`.
- Restarted `systemd-networkd`; `ip route` then showed
  `default via 192.168.122.1 dev enp7s0 ... metric 50` and
  `default via 10.10.10.1 dev enp1s0 proto static metric 100`.
- Installed Lynis (`sudo apt update; sudo apt install -y lynis`).
- Ran `sudo lynis audit system --quick --report-file /home/labadmin/assessments/debian-baseline-report.dat --logfile /home/labadmin/assessments/debian-baseline.log`.
- Lynis 3.1.4: **Hardening index 64**, 248 tests, Firewall detected,
  Malware scanner not present.
- Ran `sudo systemd-analyze security --no-pager > /home/labadmin/assessments/systemd-analyze-target-debian.txt`.

### SSH key setup (host -> targets)
- Password SSH is disabled by cloud-init `ssh_pwauth: false`, so `scp` with a
  password was refused (`Permission denied (publickey)`).
- Generated an Ed25519 key on the host (`ssh-keygen -t ed25519 -f ~/.ssh/lab_key -N ""`)
  and appended `~/.ssh/lab_key.pub` to `~/.ssh/authorized_keys` in each target
  via the console.
- Copied reports with `scp -i ~/.ssh/lab_key`.

### Copy to host
- `assessments/fedora-baseline-20261214/`: `fedora-baseline-report.html` (6.7M),
  `fedora-baseline-results.xml` (15M), `systemd-analyze-target-fedora.txt` (1.9K).
- `assessments/debian-baseline-20261214/`: `debian-baseline.log` (450K),
  `debian-baseline-report.dat` (32K), `systemd-analyze-target-debian.txt` (1.6K).

## Results
- **Fedora OpenSCAP (CIS profile):** pass 194, fail 212, notapplicable 32,
  notselected 667. The pre-hardening gap is 212 failing CIS rules on a stock
  cloud image.
- **Debian Lynis:** Hardening index **64** (248 tests, firewall detected,
  no malware scanner).
- **Fedora systemd-analyze exposure (top units):**
  `sshd.service` 9.6 UNSAFE, `cloud-init-main.service` 9.5 UNSAFE,
  `getty@tty1.service` 9.6 UNSAFE, `serial-getty@ttyS0.service` 9.6 UNSAFE,
  `user@1000.service` 9.4 UNSAFE, `auditd.service` 9.4 UNSAFE.
  These are the default no-sandboxing scores; Day 12 will harden and re-run.

## What failed and why
- `scp` with password failed: `Permission denied (publickey)`. Cause: cloud-init
  `ssh_pwauth: false`. Fixed by adding the host public key to each VM's
  `~/.ssh/authorized_keys` (via console).
- `systemd-analyze` redirect failed (`Permission denied`) because
  `/home/labadmin/assessments` was root-owned after `sudo mkdir`; the `>` runs as
  `labadmin` before `sudo`. Fixed with `sudo chown -R labadmin:labadmin`.
- `scp` of the Debian Lynis reports failed (`Permission denied`) for the same
  root-owned-file reason; fixed by `chown` and re-`scp`.
- Debian NAT NIC got the isolated IP: `10-lab.network` used `Name=en*`, matching
  both NICs. Fixed by restricting to `enp1s0` and adding `20-nat.network` for
  `enp7s0`.
- Debian default route: the isolated route had metric 0 and beat the NAT route
  (metric 1024), giving `Destination Port Unreachable` from `10.10.10.1`. Fixed
  by removing `Gateway=` from `[Network]`, adding `[Route] Metric=100` for the
  isolated default, and `[DHCPv4] RouteMetric=50` for the NAT default.
- `grep -o 'result="..."'` on the OpenSCAP XML printed nothing; the schema uses
  `<result>pass</result>` elements, not attributes. Correct extraction:
  `grep -o '<result>[a-z]*</result>' ... | sort | uniq -c`.
- First `detach-interface` used placeholder MACs (`52:54:00:XX:XX:XX` /
  `YY:YY:YY`) and failed with `No interface with MAC address ... was found`.
  Corrected with the real MACs from `domiflist`.

## What I fixed
- SSH key auth in both VMs.
- Ownership of `assessments/` on target-debian.
- Debian network config: separate static isolated NIC (`enp1s0`) and DHCP NAT
  NIC (`enp7s0`), with explicit route metrics.
- Detached the NAT NICs with the real MACs:
  `target-fedora default MAC 52:54:00:16:d1:73`,
  `target-debian default MAC 52:54:00:0e:55:4e`.

## Isolation re-check after NAT detach
- `target-fedora`: `ping 8.8.8.8` -> 100% packet loss (after detach); `ip route` shows
  only the isolated default via 10.10.10.1.
- `target-debian`: `ping 8.8.8.8` -> 100% packet loss (after detach); `ip route` shows
  only the isolated default via 10.10.10.1 (metric 100).
- `kali` -> `ping 10.10.10.20`: 2 received.

## One question I still have
- On Day 13, rebuilding target-debian from `infra/cloud-init/debian/user-data`
  will write the old `Name=en*` `10-lab.network` again. I must update
  `infra/cloud-init/debian/user-data` to the corrected two-file config
  (`enp1s0` static, `enp7s0` DHCP) so the rebuild is reproducible.
