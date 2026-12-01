# NetBackup 11.2 Lab Setup on RHEL 10.2 (VMware Workstation)

A documented, reproducible procedure for building a personal NetBackup learning lab: a single-VM NetBackup Primary Server on Red Hat Enterprise Linux 10.2, with dedicated LVM/XFS backup storage, an evaluation license, and a first successful backup job.

**Author:** Emdadul Haque Talha
**Period:** 30 November 2026 to 1 December 2026
**Status:** Installation complete; first backup verified; restore verification in progress

---

## Table of Contents

1. [Purpose and Scope](#1-purpose-and-scope)
2. [Lab Environment](#2-lab-environment)
3. [Architecture](#3-architecture)
4. [Setup Procedure](#4-setup-procedure)
   - [Phase 1: Backup Storage](#phase-1-backup-storage)
   - [Phase 2: Network and System Preparation](#phase-2-network-and-system-preparation)
   - [Phase 3: Installation Media](#phase-3-installation-media)
   - [Phase 4: NetBackup Installation](#phase-4-netbackup-installation)
   - [Phase 5: Post-Installation Verification](#phase-5-post-installation-verification)
   - [Phase 6: Storage Unit, Policy and First Backup](#phase-6-storage-unit-policy-and-first-backup)
5. [Issues Encountered and Resolutions](#5-issues-encountered-and-resolutions)
6. [Known Limitations](#6-known-limitations)
7. [Next Steps](#7-next-steps)
8. [Disclaimer](#8-disclaimer)

---

## 1. Purpose and Scope

The goal of this lab is not only to install NetBackup, but to understand its architecture, storage, networking and backup workflow well enough to explain and troubleshoot it.

This document covers:

- Preparing a RHEL server and a dedicated backup disk.
- Installing NetBackup 11.2.0.1 as a Primary Server using an evaluation license.
- Configuring a BasicDisk storage unit and a first backup policy.
- Every issue encountered during the build, with its root cause and resolution.

Out of scope for this iteration: Media Server and Client expansion, MSDP (deduplication), catalog disaster-recovery configuration, and production hardening.

---

## 2. Lab Environment

| Component | Value |
|---|---|
| Hypervisor | VMware Workstation (Windows host laptop) |
| Guest OS | Red Hat Enterprise Linux 10.2 (kernel `6.12.0-211.7.3.el10_2.x86_64`) |
| NetBackup | Enterprise Server **11.2.0.1** (`NetBackup_11.2.0.1_LinuxR_x86_64.tar.gz`, about 2.8 GB) |
| Role | Primary Server (single VM; no separate Media Server or Client) |
| License | Evaluation license (60 days) |
| vCPU / RAM | 4 vCPU / 8 GB (the installer recommends 16 GB) |
| Disk 1 (OS) | `/dev/nvme0n1`, 100 GB |
| Disk 2 (backup) | `/dev/sda`, 100 GB, exposed as `/backup` (90 GB XFS on LVM) |
| Network | NAT (VMnet8), interface `ens160`, `192.168.190.128/24` (DHCP), gateway `192.168.190.2` |
| Hostname | `nbu-primary.lab.local` |
| Service accounts | `nbwebsvc` (web services), `nbsvcusr` (service and database user) |
| Web UI | `https://nbu-primary.lab.local/webui/login` |
| SELinux | Permissive |
| Firewall | `firewalld` active; `443/tcp` opened |

> **Important:** Device names such as `/dev/sda` are specific to this VM. Always verify with `lsblk` before partitioning or formatting any disk.

---

## 3. Architecture

### 3.1 Logical layout

```text
Windows host (browser)
        |  HTTPS 443
        v
nbu-primary.lab.local (RHEL 10.2 VM)
  |- NetBackup Primary Server 11.2.0.1
  |- PostgreSQL catalog (NBDB, NBAZDB)
  |- Web UI (Tomcat) and message broker
  |- /backup (90 GB XFS) -> backup storage
```

### 3.2 Storage stack

```text
VMware Workstation
 |- Disk 1: /dev/nvme0n1 (100 GB) -> RHEL OS (EFI, /boot, LVM: rhel-root, rhel-swap)
 |- Disk 2: /dev/sda (100 GB)     -> Backup storage
      GPT -> /dev/sda1 -> LVM PV -> VG: vg_backup
          -> LV: lv_backup (90 GB) -> XFS -> /backup
```

OS and backup data are placed on separate disks so that a full backup volume cannot exhaust the operating system's storage.

### 3.3 NetBackup roles

| Role | Function |
|---|---|
| Primary Server | Control plane: catalog, policies, schedules, job management |
| Media Server | Moves backup data to storage |
| Client | System whose data is protected |

In this lab a single VM performs the Primary Server role and hosts the backup storage.

---

## 4. Setup Procedure

All commands are run as `root` on the RHEL VM unless stated otherwise.

### Phase 1: Backup Storage

**1.1 Identify the disks (read-only checks)**

```bash
lsblk
fdisk -l /dev/sda
wipefs -n /dev/sda      # -n = dry run, nothing is erased
```

**1.2 Create a GPT partition**

```bash
fdisk /dev/sda
# g  (new GPT table), n  (new partition), Enter x3 (defaults), p  (review), w  (write)
```

**1.3 Create the LVM stack**

```bash
pvcreate /dev/sda1
vgcreate vg_backup /dev/sda1
lvcreate -L 90G -n lv_backup vg_backup    # about 10 GB intentionally left free in the VG
pvs; vgs; lvs
```

**1.4 Create the filesystem and mount it**

```bash
mkfs.xfs /dev/vg_backup/lv_backup          # destructive: run only on the intended empty volume
mkdir -p /backup
mount /dev/vg_backup/lv_backup /backup
df -hT /backup
```

**1.5 Make the mount persistent**

```bash
blkid /dev/vg_backup/lv_backup             # obtain the UUID
cp -p /etc/fstab /etc/fstab.bak
echo 'UUID=<uuid-from-blkid>  /backup  xfs  defaults  0  0' >> /etc/fstab
umount /backup && mount -a                 # validates the fstab entry
systemctl daemon-reload
findmnt --verify                           # expected: no errors or warnings
findmnt /backup
```

### Phase 2: Network and System Preparation

**2.1 Network verification**

```bash
ip -br address
ip route
nmcli -g ipv4.method connection show ens160   # "auto" indicates DHCP
ping -c 4 192.168.190.2                        # gateway
ping -c 4 8.8.8.8                              # internet
getent hosts google.com                        # DNS
```

**2.2 Hostname resolution**

```bash
hostnamectl
cp -p /etc/hosts /etc/hosts.bak
# Add to /etc/hosts:
#   192.168.190.128   nbu-primary.lab.local   nbu-primary
getent ahostsv4 nbu-primary.lab.local
hostname -I
```

**2.3 Time synchronization, SELinux, firewall, resources**

```bash
timedatectl
chronyc tracking
getenforce
systemctl is-active firewalld
firewall-cmd --list-all
dnf repolist                  # no repositories: system is not registered with Red Hat
free -h; nproc; ulimit -n
df -h / /boot /backup
```

### Phase 3: Installation Media

**3.1 Transfer the installer (run on the Windows host in PowerShell)**

```powershell
scp "C:\path\to\NetBackup_11.2.0.1_LinuxR_x86_64.tar.gz" <standard-user>@192.168.190.128:/tmp/
```

Direct root SSH password login is disabled by default on RHEL, so a standard user and `/tmp` are used as the landing area.

**3.2 Stage, verify and extract (on the VM)**

```bash
mkdir -p /backup/nbu_install
mv /tmp/NetBackup_11.2.0.1_LinuxR_x86_64.tar.gz /backup/nbu_install/
cd /backup/nbu_install
gzip -t NetBackup_11.2.0.1_LinuxR_x86_64.tar.gz && echo "gzip OK"   # integrity check
tar -tzf NetBackup_11.2.0.1_LinuxR_x86_64.tar.gz | head -20         # list contents only
tar -xzf NetBackup_11.2.0.1_LinuxR_x86_64.tar.gz
```

The extracted media contains the `install` script, `Doc/`, `LICENSE`, `linuxR_x86/` (packages) and answer-file templates for Primary, Media and Client installs.

### Phase 4: NetBackup Installation

**4.1 Take a VM snapshot** (`before-netbackup-install`) so the system can be rolled back.

**4.2 Install the `libcrypt.so.1` compatibility library from the RHEL ISO**

RHEL 10 ships `libcrypt.so.2`; the installer requires `libcrypt.so.1`, provided by `libxcrypt-compat`. The system is not registered with Red Hat, so the package is taken from the installation DVD.

```bash
# Attach the RHEL 10.2 DVD ISO in VMware (Settings > CD/DVD > Connected)
mkdir -p /mnt/iso
mount -o ro /dev/sr0 /mnt/iso
find /mnt/iso -name 'libxcrypt-compat*'
rpm -ivh /mnt/iso/AppStream/Packages/libxcrypt-compat-4.4.36-10.el10.x86_64.rpm
ldconfig -p | grep libcrypt.so.1
```

A `NOKEY` signature warning appears because the Red Hat signing key is not imported; it is expected for packages installed directly from the ISO.

**4.3 Create the required users and group**

```bash
groupadd nbwebgrp
useradd -g nbwebgrp -c 'NetBackup Web Services application account' -d /usr/openv/wmc nbwebsvc
useradd -G nbwebgrp -c 'NetBackup service user' nbsvcusr
id nbsvcusr          # nbwebgrp must appear as a secondary group
id -nG nbsvcusr      # must not include "wheel" (sudo)
```

Installer requirements for the service user: not `root`, no sudo privileges, not `nbwebsvc`, and `nbwebgrp` as a secondary group.

**4.4 Set SELinux to Permissive**

The installer reported that SELinux in Enforcing mode affects installation and operation.

```bash
setenforce 0
cp -p /etc/selinux/config /etc/selinux/config.bak
sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config
grep ^SELINUX= /etc/selinux/config
```

**4.5 Run the installer**

```bash
cd /backup/nbu_install/NetBackup_11.2.0.1_LinuxR_x86_64
./install
```

| Installer prompt | Response | Rationale |
|---|---|---|
| Do you wish to continue? | `y` | Proceed to installer checks |
| Is this host the primary server? | `y` | Single-VM Primary Server |
| Disaster recovery of a primary server? | `n` | Fresh installation |
| Service user account name | `nbsvcusr` | Pre-created user; also becomes the database user |
| Install IT Analytics Data Collector? | `n` | Requires a separate portal; not needed |
| Install NetBackup and Media Manager files? | `y` | All critical checks passed; non-critical warnings accepted |
| BAR GUI option | `2` (exclude) | The Web UI is used instead |
| DirectIO option | `2` (exclude) | Applies only to Cohesity Data Protect clusters |
| License files downloaded from portal? | `n` | No production license available |
| Use an evaluation license? | `y` | Full feature set for 60 days |
| Use `nbu-primary.lab.local` as server name? | `y` | FQDN matching hostname and `/etc/hosts` |
| Add media servers now? | `n` | None in this lab |
| Start job-related daemons? | `y` | Required for backup and restore |

Installer pre-checks: all **critical** checks passed (including `unsupported_platform`, reported as a supported platform). Two **non-critical** warnings were accepted: memory (8 GB versus 16 GB recommended) and `ulimit_root` (1024 versus 8192).

### Phase 5: Post-Installation Verification

```bash
/usr/openv/netbackup/bin/bpps -a
cat /usr/openv/netbackup/bin/version        # expected: 11.2.0.1
free -h
ss -tlnp | grep -E ':(443|1556|13724|13782) '

firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --reload
firewall-cmd --list-ports
```

Observed: core daemons running (`nbemm`, `nbjm`, `nbpem`, `bprd`, `bpdbm`, PostgreSQL, `nbatd`, the Tomcat web server and `vmd`); listeners on ports 443, 1556, 13724 and 13782.

**Web UI access.** The web server certificate is issued for `nbu-primary.lab.local`, so the browser must use that name rather than the IP address. On the Windows host (elevated PowerShell):

```powershell
Copy-Item C:\Windows\System32\drivers\etc\hosts C:\Windows\System32\drivers\etc\hosts.bak
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "192.168.190.128  nbu-primary.lab.local  nbu-primary"
ipconfig /flushdns
```

Then open `https://nbu-primary.lab.local/webui/login` and sign in as `root`. A browser warning about the certificate is expected because it is issued by NetBackup's own certificate authority.

### Phase 6: Storage Unit, Policy and First Backup

**6.1 Prepare the storage directory**

```bash
mkdir -p /backup/nbu_storage
chown nbsvcusr:nbsvcusr /backup/nbu_storage
chmod 750 /backup/nbu_storage
```

**6.2 Create a BasicDisk storage unit (Web UI: Storage > Storage units > Add > BasicDisk)**

| Setting | Value |
|---|---|
| Name | `stu_basicdisk_backup` |
| Media server | `nbu-primary.lab.local` |
| Directory | `/backup/nbu_storage` |
| Staging | Disabled |

Verification:

```bash
/usr/openv/netbackup/bin/admincmd/bpstulist -L
```

**6.3 Create test data**

```bash
mkdir -p /testdata/docs
echo "NetBackup test file 1" > /testdata/docs/test1.txt
echo "NetBackup test file 2" > /testdata/docs/test2.txt
cp /etc/hosts /testdata/docs/hosts_copy.txt
dd if=/dev/urandom of=/testdata/bigfile.bin bs=1M count=50
chmod -R a+rX /testdata
sha256sum /testdata/docs/* /testdata/bigfile.bin > /root/testdata.sha256   # reference for restore validation
```

**6.4 Create the backup policy (Web UI: Protection > Policies > Add)**

| Tab | Setting |
|---|---|
| Attributes | Name `pol_testdata_full`; policy type `Standard`; storage `stu_basicdisk_backup` |
| Schedules | `full_backup`, type Full Backup, default retention |
| Clients | `nbu-primary.lab.local` (hardware/OS: Linux, RedHat) |
| Backup selections | `/testdata` |

A manual backup was then started from the Policies page.

**6.5 Result and verification**

```bash
ls -lhR /backup/nbu_storage
du -sh /backup/nbu_storage
/usr/openv/netbackup/bin/admincmd/bpimagelist -U
```

Observed: the job completed successfully; about 51 MB of image data in `/backup/nbu_storage`; one Full Backup image for `pol_testdata_full` containing 6 items (51,232 KB), expiring 15 December 2026 under the default retention.

---

## 5. Issues Encountered and Resolutions

| # | Issue / Symptom | Root cause | Resolution |
|---|---|---|---|
| 1 | After editing `/etc/fstab`, `mount` warned that systemd still uses the old version | systemd retained units generated from the previous `fstab`; the mount itself succeeded | `systemctl daemon-reload`, then `findmnt --verify` |
| 2 | OS disk is 100 GB but the `rhel` VG is only about 37 GB; `fdisk -l` reports `GPT PMBR size mismatch` | The disk was probably about 40 GB at install time and enlarged afterwards; the partition table kept the old size | No impact; about 60 GB remains unallocated. Left unchanged for now. Growth path if needed: `growpart`, `pvresize`, `lvextend`, `xfs_growfs` (after a snapshot) |
| 3 | `getent hosts $(hostname)` returned `::1`; `/etc/hosts` had no active IPv4 entry (a commented line carried an outdated IP) | No active mapping for the FQDN. `getent hosts` queries IPv6 first and the `myhostname` NSS module can answer with `::1` (probable cause) | Added `192.168.190.128 nbu-primary.lab.local nbu-primary`; confirmed with `getent ahosts` and `ping` |
| 4 | The standard `::1 localhost ...` line disappeared from `/etc/hosts` after editing | Wrong line deleted in `vi` | Re-added with `echo '...' >> /etc/hosts`. Lesson: back up system files before editing |
| 5 | `mv` failed with "No such file or directory" | The file is `.tar.gz`, not `.tar`, and the transfer had not yet been run | Used the exact file name and completed the `scp` transfer |
| 6 | Direct `scp` as root was not possible | RHEL disables root password login over SSH by default | Transferred as a standard user to `/tmp`, then moved the file as root |
| 7 | Installer error: `libcrypt.so.1` not present | RHEL 10 provides `libcrypt.so.2`; NetBackup needs the legacy `.so.1` from `libxcrypt-compat` | Installed `libxcrypt-compat` from the RHEL ISO |
| 8 | `mount /dev/sr0` failed with "Can't open blockdev"; `sr0` showed 1024 MB | The ISO was not actually connected in VMware | Connected the ISO (Settings > CD/DVD > Connected); `sr0` then reported 10.3 GB and mounted |
| 9 | `rpm -ivh /mnt/iso/.../file.rpm` failed | The `...` was a placeholder, not a real path | Used the full path returned by `find` |
| 10 | `dnf repolist`: no repositories available | System not registered with Red Hat | Installed the required RPM directly from the ISO. Alternatives: Red Hat Developer subscription or an ISO-based local repository |
| 11 | Installer error: `WEBSVC_USER 'nbwebsvc' does not exist` | The web service user and group must exist before a Primary Server install | Created `nbwebgrp` and `nbwebsvc` |
| 12 | Invalid input entered at the service-user prompt | Prompt misread | Exited with `Ctrl+C` (nothing installed yet), created `nbsvcusr`, reran the installer |
| 13 | Warning: SELinux in Enforcing mode | The installer states Enforcing mode interferes with installation and operation | Set SELinux to Permissive (runtime and persistent, with a config backup). The vendor article was not reviewed in detail |
| 14 | Warning `ulimit_root: 1024 too low` persisted after `ulimit -n 8192` | `ulimit -n` affects only the current shell; the installer likely reads persistent configuration (assumption) | Non-critical; installation unaffected. Permanent fix deferred (see Section 7) |
| 15 | Warning: 8 GB RAM versus 16 GB recommended | VM sized to the host laptop | Accepted as non-critical. After installation: about 2.7 GB available, swap essentially unused |
| 16 | Web UI error `8963`: host name not present in the web server certificate | Accessed via IP address; the certificate is issued for the FQDN | Added the FQDN to the Windows `hosts` file and used `https://nbu-primary.lab.local/webui/login` |
| 17 | Observation: storage unit reports `Ok On Root: yes` | Setting allows the storage path to reside on the root filesystem | No impact while `/backup` is a separate mounted filesystem. Risk: if `/backup` fails to mount, backups could fill the root filesystem. To be reviewed and verified in a reboot test |
| 18 | Observation: backup files are owned by `root` (not `nbsvcusr`) | The writing process ran as `root`, contrary to the initial assumption | No functional impact; the storage directory ownership is permissive enough |

---

## 6. Known Limitations

- **Platform support.** Documentation for NetBackup 11.2 was searched for Primary/Media Server support on RHEL 10.x and no listing was found; Oracle Linux 10.1 and Rocky Linux 10.1 appear as newly added. The installer's own check nevertheless reported RHEL 10.2 as a supported platform. The complete compatibility list was not reviewed. This lab is therefore suitable for learning, not as a reference production design.
- **Evaluation license.** Valid for 60 days; NetBackup stops working when it expires. The exact expiry date should be confirmed in the Web UI.
- **Memory.** 8 GB versus the recommended 16 GB; heavier features (for example MSDP) may require more.
- **DHCP address.** A changed IP would invalidate `/etc/hosts` and the Windows `hosts` entry. A static address (outside the VMware DHCP range) is planned.
- **`ulimit`.** The open-files limit has not been made persistent.
- **Unallocated OS disk space.** About 60 GB remains unused on the OS disk.
- **Catalog recovery.** The installer warns that catalog backups fail until a disaster-recovery passphrase is set; this is not yet configured.
- **SELinux.** Running in Permissive mode as a result of the installer warning.
- **Red Hat registration.** The system is not registered; package installs rely on the ISO.

---

## 7. Next Steps

- [ ] Restore the test data to an alternate location and validate checksums (`sha256sum -c`)
- [ ] Simulate file loss and restore to the original location
- [ ] Review job details and logs in the Activity monitor; practise troubleshooting a failed job
- [ ] Configure a static IP and update both `hosts` files
- [ ] Make the `ulimit` setting persistent
- [ ] Configure the catalog disaster-recovery passphrase and run a catalog backup
- [ ] Perform a reboot test (confirm `/backup` mounts and NetBackup services start)
- [ ] Evaluate an MSDP (deduplication) storage unit after checking memory requirements
- [ ] Add a second VM as a Client

---

## 8. Disclaimer

This repository documents a personal learning environment. NetBackup is used under an evaluation license in accordance with the vendor's terms. Commands that modify disks, partitions, filesystems or system configuration are destructive if run against the wrong target; always verify device names and take backups or snapshots first. Statements marked as assumptions or probable causes were not confirmed against vendor documentation.
