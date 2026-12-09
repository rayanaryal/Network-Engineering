# 🏠 Rajan's Home Lab

A hands-on home lab for learning **networking, Linux and system administration**, built while studying for the **CCNA** and working towards network/sysadmin roles.

Everything here was built step by step on real (second-hand) hardware: a WatchGuard firewall running Ubuntu, and an HP desktop running Proxmox.

---

## 📑 Contents

1. [Lab overview](#-lab-overview)
2. [Network diagram](#-network-diagram)
3. [IP address plan](#-ip-address-plan)
4. [Projects](#-projects)
   - [1. Ubuntu firewall/router (fw01)](#1-ubuntu-firewallrouter-fw01)
   - [2. Bridging a camera to the home network](#2-bridging-a-camera-to-the-home-network)
   - [3. Proxmox virtualisation server (pve01)](#3-proxmox-virtualisation-server-pve01)
   - [4. Web server: Achar Sathiko website (web01)](#4-web-server-achar-sathiko-website-web01)
   - [5. Mini NAS with Samba (nas01)](#5-mini-nas-with-samba-nas01)
   - [6. RAID 5 lab with mdadm](#6-raid-5-lab-with-mdadm)
   - [7. Rocky Linux VM: manual install (in progress)](#7-rocky-linux-vm-manual-install-in-progress)
5. [Troubleshooting log](#-troubleshooting-log)
6. [Security rules I follow](#-security-rules-i-follow)
7. [Roadmap](#-roadmap)
8. [Skills practised](#-skills-practised)

---

## 🧭 Lab overview

| Device | Hardware | OS / role |
|---|---|---|
| **fw01** | WatchGuard firewall appliance | Ubuntu Server 24.04 LTS: router, firewall, DHCP/DNS (dnsmasq) for the lab |
| **pve01** | HP desktop, 6-core Intel CPU, 4 GB RAM, ~500 GB NVMe SSD + 27 GB Optane | Proxmox VE 9 (Debian 13): hypervisor |
| **web01** | LXC container on pve01 | Debian + nginx: website |
| **nas01** | LXC container on pve01 | Debian + Samba: file share |
| **lab-rocky** | VM on pve01 | Rocky Linux 9: install practice |
| Linux laptop | — | Ubuntu desktop client |
| Mac | — | macOS client |

---

## 🗺️ Network diagram

```
                Internet
                   │
            Home router (192.168.0.1)
                   │  home network 192.168.0.0/24
      ┌────────────┼──────────────────────┐
      │            │                      │
     Mac        fw01 br0 (192.168.0.5)   IP camera (bridged)
 192.168.0.17      │
                 fw01  ── nftables firewall + NAT
                   │ ens32 (192.168.50.1)
                   │  lab network 192.168.50.0/24
      ┌────────────┼─────────────────────────┐
      │            │                         │
 Linux laptop    pve01 (192.168.50.10)
 (DHCP .115)       ├── web01  (192.168.50.20)  nginx
                   ├── nas01  (192.168.50.30)  Samba
                   └── lab-rocky VM (in progress)
```

---

## 🔢 IP address plan

**Lab network: `192.168.50.0/24`**

| Address | Device |
|---|---|
| `.1` | fw01 (lab gateway, DHCP + DNS) |
| `.10` | pve01 (Proxmox web UI on port **8006**) |
| `.20` | web01 |
| `.30` | nas01 |
| `.100 – .200` | DHCP pool |

**Home network: `192.168.0.0/24`** (managed by the home router)

| Address | Device |
|---|---|
| `.5` | fw01 br0 (via DHCP; it was `.14` before, see the troubleshooting log) |
| `.16` | IP camera |
| `.17` | Mac |

> These are private (RFC 1918) addresses. They only work inside my home, so they're safe to publish.

---

## 🛠️ Projects

### 1. Ubuntu firewall/router (fw01)

Turned an old **WatchGuard** firewall appliance into a Linux router running Ubuntu Server.

- **Netplan** for interface configuration (`/etc/netplan/10-fw01.yaml`)
- **nftables** firewall with a **least-access** forward policy
- **NAT (masquerade)** so the lab can reach the internet
- **dnsmasq** handing out DHCP and DNS on the lab side

Example least-access rule: only SMB from the home network to the NAS is allowed in.

```nft
iifname "br0" oifname "ens32" ip daddr 192.168.50.30 tcp dport 445 accept
```

### 2. Bridging a camera to the home network

Plugged an IP camera (via a PoE switch) into a spare firewall port and made it part of the **home** network, not the lab.

- Created a **Linux bridge `br0`** joining port 0 (`enp1s8`) and port 2 (`ens33`)
- Kept the original MAC address on the bridge, so DHCP still recognised fw01
- Disabled STP on the bridge (`stp: false`)
- Updated every nftables rule from `enp1s8` → `br0`

```yaml
bridges:
  br0:
    interfaces: [enp1s8, ens33]
    macaddress: 00:90:7f:89:90:a8
    dhcp4: true
    parameters:
      stp: false
```

**Tools used:** `tcpdump`, `bridge fdb`, `ip neigh`, `ip -br a`

### 3. Proxmox virtualisation server (pve01)

Installed **Proxmox VE** on the HP desktop.

- Switched repositories: disabled **enterprise**, enabled **pve-no-subscription**
- Fixed the clock with **chrony** (`timedatectl set-timezone Australia/Darwin`, `chronyc makestep`)
- Set **Start at boot** on containers so services survive a reboot
- Learned **LXC containers vs VMs** (KVM/QEMU, needs VT-x: confirmed with `grep -E 'vmx|svm' /proc/cpuinfo`)
- Learned unprivileged containers and **UID mapping** (container uid 1000 = host uid 101000)

### 4. Web server: Achar Sathiko website (web01)

Hosted a small business website for a friend's homemade achar (pickle) business.

- **nginx** serving `/var/www/html/index.html`
- Hand-written **HTML** (structure, products, WhatsApp order links)
- Created a normal user + `chown` instead of copying files as root (`scp` as root is blocked by Debian's `PermitRootLogin prohibit-password`)
- Shared temporarily with a **Cloudflare quick tunnel**, so **no ports were opened** on the firewall

```bash
cloudflared tunnel --url http://127.0.0.1:80
```

> Lesson: `localhost` resolved to IPv6 and caused a **502** error. Using `127.0.0.1` fixed it.

### 5. Mini NAS with Samba (nas01)

Built a small NAS from a **USB stick**, to learn the concepts behind Synology-style NAS boxes.

**On pve01 (the host):**

```bash
lsblk                                   # identify the USB stick (sda), NOT the system SSD
wipefs -a /dev/sda
parted -s /dev/sda mklabel gpt mkpart primary ext4 0% 100%
mkfs.ext4 -L nasdata /dev/sda1
mkdir -p /mnt/usbnas
```

`/etc/fstab`, mounted by **label**, with `nofail` so the server still boots without the stick:

```
LABEL=nasdata  /mnt/usbnas  ext4  defaults,nofail  0  2
```

Passed the folder into the container as a **mount point**:

```bash
pct set 101 -mp0 /mnt/usbnas,mp=/srv/nas
```

**In nas01 (the container):** Samba share in `/etc/samba/smb.conf`

```ini
[nas]
   path = /srv/nas
   valid users = rajan
   read only = no
   browseable = yes
```

```bash
testparm          # check the config
smbpasswd -a rajan
systemctl restart smbd
```

**Accessing it:**

| Client | How |
|---|---|
| Linux laptop (same lab network) | Files → `Ctrl+L` → `smb://192.168.50.30/nas` |
| Mac (home network) | Static route through fw01, then Finder → `⌘K` → `smb://192.168.50.30/nas` |

```bash
# On the Mac (temporary, lost on reboot)
sudo route -n add -net 192.168.50.0/24 192.168.0.5
```

✅ **Reboot test passed:** the USB auto-mounted, the containers auto-started and the files persisted.

**Real use:** I recorded a lab session on the Linux laptop, uploaded it to the NAS, then downloaded and edited it on the Mac.

### 6. RAID 5 lab with mdadm

Simulated a disk failure and rebuild, the same thing a Synology does when a pool goes **Degraded** and you click **Repair**.

Used **loop devices** (files pretending to be disks), so no real disks were touched.

```bash
apt install mdadm
mkdir -p /root/raidlab && cd /root/raidlab
for i in 1 2 3 4 5; do truncate -s 100M disk$i.img; done
for i in 1 2 3 4 5; do losetup -f --show disk$i.img; done

# Build RAID 5 from 4 disks (loop4 = spare)
mdadm --create /dev/md0 --level=5 --raid-devices=4 /dev/loop0 /dev/loop1 /dev/loop2 /dev/loop3
mkfs.ext4 -L raidtest /dev/md0
mount /dev/md0 /mnt/raid
echo "hello RAID" > /mnt/raid/test.txt

# Kill a disk 💀
mdadm /dev/md0 --fail /dev/loop2
cat /proc/mdstat                 # [4/3] [UU_U]  → Degraded
cat /mnt/raid/test.txt           # still works ✅

# Replace and rebuild 🔄
mdadm /dev/md0 --remove /dev/loop2
mdadm /dev/md0 --add /dev/loop4
watch -n 1 cat /proc/mdstat      # [4/4] [UUUU]  → Healthy
```

| Linux (mdadm) | Synology DSM |
|---|---|
| `mdadm --create` | Create storage pool |
| `--fail` → `[UU_U]` | Pool **Degraded** 🟠 |
| `--remove` + `--add` | Replace drive → **Repair** |
| `[UUUU]` | Pool **Healthy** 🟢 |

**Lessons:**
- RAID 5 survives **one** failed disk, not two. Usable space = disks − 1.
- While Degraded there is **no safety net**, so replace the failed disk quickly.
- **RAID is not a backup.** Follow the **3-2-1** rule.

Completed twice: once guided, once on my own.

### 7. Rocky Linux VM: manual install (in progress)

Following my mentor's Linux course (IT Education Nepal), which uses CentOS 7. I'm using **Rocky Linux 9**, the modern replacement with the same installer.

- VM 102 `lab-rocky`: 1 core, 1.5 GB RAM, 15 GB disk on `local-lvm`, bridge `vmbr0`
- **Snapshot `empty`** taken before install, so I can roll back and practise again
- Manual partitioning (Standard Partition, xfs):

| Mount point | Size | Purpose |
|---|---|---|
| `/boot` | 1 GiB | kernel + bootloader |
| `swap` | 2 GiB | virtual memory |
| `/` | rest (~12 GiB) | operating system |

- Next: network & hostname setup, then verify with `lsblk -f`, `df -h`, `ip a`

---

## 🔍 Troubleshooting log

Real problems I hit and how I fixed them:

| Problem | Cause | Fix |
|---|---|---|
| Lab lost internet after creating the bridge | nftables rules still referenced `enp1s8` | `sed` replaced `enp1s8` → `br0` |
| `apt` errors: *"not live until…"* | Server clock was months behind | `timedatectl` + `chronyc makestep` |
| Camera not found on the network | Old static IP + **faulty patch cable** | Replaced the cable, factory reset → DHCP |
| Mac couldn't open the camera page | macOS **Local Network** permission | Another browser worked |
| Tunnel showed **502** | `localhost` → IPv6 | Use `127.0.0.1` |
| Website down after a server reboot | Container not set to auto-start | **Start at boot** |
| `parted: command not found` | Not installed | `apt install parted` |
| pve01: *"Temporary failure in name resolution"* | DNS broke briefly while fw01's home IP changed | Tested `ping 8.8.8.8` (works) vs `ping google.com` (fails) → DNS only; `dig @192.168.50.1` confirmed dnsmasq; resolved |
| Mac couldn't reach the NAS | fw01's home IP changed **.14 → .5** (DHCP) | Updated the Mac's static route |
| Video from the NAS showed `?` on the Mac | File had lost its extension | `file` → MP4 → renamed to `.mp4` |
| `losetup: disk.img: No such file` | Typed `$1` instead of `$i` | Variables matter: letter **i** vs number **1** |

**Method I follow:** test by **IP** first, then by **name**; check each layer (cable → IP → route → port → service).

---

## 🔒 Security rules I follow

- **Never expose SMB (445) to the internet.** It's NAS access inside the home only.
- **Least-access firewall:** only allow the exact traffic needed.
- **No passwords in files**, scripts or this repo.
- **Personal files only** on the lab NAS, never work data.
- Always run `lsblk` and check sizes **before** wiping, formatting or RAID commands.
- Blur passwords, router labels and VPN details in any screenshots or videos.
- Explain and back up before changing the firewall or Proxmox (`*.backup` copies of configs).

---

## 🚀 Roadmap

- [x] Ubuntu firewall/router
- [x] Proxmox server + containers
- [x] Web server + Cloudflare tunnel
- [x] Mini NAS with Samba
- [x] RAID 5 lab (fail + rebuild)
- [ ] Rocky Linux VM: finish the install (network, hostname, users)
- [ ] DHCP reservation on the home router so fw01 keeps a fixed IP
- [ ] Practice containers for friends learning Linux (access via VPN)
- [ ] `lab01` practice container + snapshots for the Linux course
- [ ] VPN (WireGuard / Tailscale)
- [ ] Permanent Cloudflare tunnel for the website
- [ ] DMZ for web01 using VLANs
- [ ] FreePBX / VoIP lab with an IP phone
- [ ] First Windows Server / OPNsense VM
- [ ] Upgrade fw01 to Ubuntu 26.04 LTS (with backups)
- [ ] Linux From Scratch

---

## 🧠 Skills practised

**Networking:** subnetting, static routes, NAT, bridging, DHCP, DNS, STP, ARP, firewall rules (nftables), troubleshooting by layer

**Linux:** Debian/Ubuntu admin, netplan, systemd (`systemctl`), apt, users & permissions, `fstab`, partitioning (`parted`, `lsblk`, `mkfs`), mounting, `/proc`, `/dev`, logs (`/var/log`, `journalctl`)

**Storage:** Samba/SMB, NAS concepts, RAID 5 with `mdadm`, file systems (ext4, xfs), backups vs RAID

**Virtualisation:** Proxmox VE, LXC containers, KVM VMs, snapshots, bridges (`vmbr0`)

**Web:** nginx, HTML, Cloudflare tunnels

---

*Built and documented by Rajan Aryal, Master of IT (Cyber Security), studying for the CCNA.*
