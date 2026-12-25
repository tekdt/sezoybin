<p align="center">
  <img src="logo-256.png" alt="SEZOY" width="128">
</p>

<h1 align="center">SEZOY</h1>

<p align="center"><strong>Windows installation software for IT technicians and repair shops. One browser dashboard creates USB boot drives, boots machines over your network, and runs unattended Windows setup.</strong></p>

<p align="center"><strong>English</strong> | <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><a href="https://tekdt.org/download">Download</a> · <a href="https://tekdt.org/docs">Documentation</a> · <a href="#video-guides">Video guides</a> · <a href="https://github.com/tekdt/sezoybin/releases">Releases</a></p>

---

## What SEZOY does

SEZOY is Windows deployment software by TekDT. It runs on one 64-bit Windows 10/11 PC or a Debian-family Linux machine, and you control it from a web browser. The target machine needs nothing installed: it boots from a USB stick or from the network, receives your saved Windows configuration, and installs while you watch from the dashboard.

SEZOY handles three jobs:

1. **Boot the target machine** from a USB stick, over your LAN or Wi-Fi, or over the Internet.
2. **Apply a saved Windows setup** so the machine skips the manual setup screens.
3. **Show and control the machine** while it installs, with live progress, screen view and logs.

Technicians, repair shops and small IT teams use SEZOY. It prepares a Windows installation. It does not repair an existing Windows installation.

Full documentation: <https://tekdt.org/docs>.

### Three ways to reach a machine

| Route | Where the target machine is | How it boots |
|---|---|---|
| **USB drive** | Anywhere, with no network | From a USB stick created by SEZOY |
| **LAN or Wi-Fi** | On the same local network or Wi-Fi access point | PXE or HTTP Boot from the SEZOY Boot Server |
| **Internet mode** | Anywhere with an Internet connection | From a prepared USB stick or internal disk; data travels over ports 443 and 80 under your SEZOY account |

<details>
<summary><strong>Video: What SEZOY does (2:11)</strong></summary>

<a href="videos/what-is-sezoy_en.mp4"><img src="videos/previews/what-is-sezoy.gif" alt="What SEZOY does"></a>

English: [watch](videos/what-is-sezoy_en.mp4) · [subtitles](videos/subtitles/what-is-sezoy_en.srt)  
Tiếng Việt: [xem](videos/what-is-sezoy_vi.mp4) · [phụ đề](videos/subtitles/what-is-sezoy_vi.srt)

</details>

---

## Install SEZOY

Download the installer from the [Download page](https://tekdt.org/download) or the [Releases](https://github.com/tekdt/sezoybin/releases) page.

| Platform | Package | Notes |
|---|---|---|
| Windows 10/11 x64 | `.msi` / `.exe` | Install per user, then run SEZOY as Administrator so DHCP port 67 and TFTP port 69 can open. |
| Windows package managers | WinGet, Chocolatey | Package IDs are listed in the documentation. |
| Linux (beta, Debian family) | `SEZOY-beta.deb` | Run `sudo apt install ./SEZOY-beta.deb`, then `sudo systemctl enable --now sezoy`. Run as root. |

- **First launch needs Internet** for one-time activation and tool downloads. After that SEZOY runs offline.
- The built-in **FREE** license starts without a key request.
- Open the dashboard at `https://localhost:5893/dashboard/` on the server, or `https://<server-ip>:5893/dashboard/` from another machine on the network.
- On Windows, the first run asks how to create the HTTPS certificate (your own key or a SEZOY-generated key) and whether to install it into the Windows trust store.
- On Linux, start with `sudo sezoy --no-delay` or through the `sezoy` systemd unit. The first terminal start asks the same TLS question. On a headless server, place your key files in `/opt/sezoy/Keys/` before starting.

<details>
<summary><strong>Video: Install and first run (3:15)</strong></summary>

<a href="videos/install-and-first-run_en.mp4"><img src="videos/previews/install-and-first-run.gif" alt="Install and first run"></a>

English: [watch](videos/install-and-first-run_en.mp4) · [subtitles](videos/subtitles/install-and-first-run_en.srt)  
Tiếng Việt: [xem](videos/install-and-first-run_vi.mp4) · [phụ đề](videos/subtitles/install-and-first-run_vi.srt)

</details>

### Ports the server uses

| Port | Protocol | Purpose |
|---|---|---|
| 67 | UDP | DHCP / ProxyDHCP |
| 69 | UDP | TFTP seed for PXE boot |
| 5893 | TCP (HTTPS) | Dashboard, API, API documentation and update downloads |
| 6824 | TCP (HTTP) | Network boot files, ISO files and ISO streaming |
| 3260 | TCP | Network disk for Windows installation clients |
| 10809 | TCP | Network disk for Linux boot clients |
| 45585 | UDP | Lets clients find the server again after its address changes. SEZOY does not open this port itself; open it manually on Linux when needed. |

The dashboard always listens on port 5893. Boot services listen on the adapter selected in Step 1.

---

## The 3-step workflow

The dashboard is a single-page application at `https://localhost:5893/dashboard/`. It organizes deployment into three steps.

<details>
<summary><strong>Video: USB stick and network boot (2:45)</strong></summary>

<a href="videos/usb-and-network-boot_en.mp4"><img src="videos/previews/usb-and-network-boot.gif" alt="USB stick and network boot"></a>

English: [watch](videos/usb-and-network-boot_en.mp4) · [subtitles](videos/subtitles/usb-and-network-boot_en.srt)  
Tiếng Việt: [xem](videos/usb-and-network-boot_vi.mp4) · [phụ đề](videos/subtitles/usb-and-network-boot_vi.srt)

</details>

### Step 1: Boot Device or Boot Server

Only one mode is active at a time.

**USB Drive mode**

- Select a connected USB drive. The list can include internal disks, so check the selected drive.
- Choose **GPT (UEFI)** or **MBR (Legacy BIOS)** and a format: exFAT, NTFS or FAT32.
- Fill unused space, remove Windows editions you do not need, choose a boot theme and include selected software.
- Auto Disk Selection supports No, FIRST, MAX, MIN, CLOSEST and DISKID (SEZOY mode only).

**Boot Server mode**

- Pick the network adapter that faces the client network. Tick **Show virtual adapters** only for VMware, Hyper-V or other virtual NICs.
- PXE (TFTP) and HTTP Boot (TCP 6824) start with the Boot Server.
- DHCP mode is set in **Settings → DHCP**: ProxyDHCP (default), Full DHCP or External.
- **Wi-Fi AP Boot:** when the machine has no Ethernet adapter and the Wi-Fi card supports access point mode, SEZOY offers a Wi-Fi Access Point entry. Windows needs the optional WinDivert add-on; Wi-Fi AP Boot is experimental on Linux.
- Configuration is locked while the Boot Server runs. Click **Stop Boot Server** to edit it.

### Step 2: ISO management

| Tab | What it does |
|---|---|
| **ISO List** | Uses ISOs already on the machine: add or remove files, choose Windows editions, and enable or disable the `tekdt-hwdiag-live-linux.iso` diagnostic image |
| **Microsoft download** | Choose edition, language and architecture, then download an official Windows 10/11 ISO (Windows hosts only) |
| **Fido Script** (Windows hosts only) | Downloads several Windows versions through Fido; hidden on Linux. Avoid repeated requests because Microsoft may throttle temporarily |
| **Linux Distro** (needs Internet) | Browse distribution, edition and version from the SEZOY Linux catalog; Linux ISOs always boot in Manual install mode |

**Deployment modes for Windows editions**

| Mode | What happens at install time | When to use it |
|---|---|---|
| **SEZOY**, default | SEZOY partitions the disk, applies the Windows image, loads matching drivers, applies your saved system settings and supports Auto Disk Selection | Bulk, hands-off installs configured in the Unattend Generator |
| **Microsoft Setup (Standard Setup)** | Starts the ISO's original `setup.exe` with enhanced partitioning, full unattend support, Data Image support and Windows 11 hardware-check bypass | When you need Microsoft's own setup flow or manual control |

On USB, each ISO takes one mode (radio buttons). On Boot Server, you can tick several modes; each client's Deployment Profile selects the mode it uses at boot.

Attach one preset to each Windows ISO in the install-mode column. An ISO without a preset stops and waits for manual input at boot.

### Step 3: Apps after install

Browse the WinGet catalog on the dashboard. Search, filter by category, rescan and tick packages in **Browse Catalog**, review them in **Selected Packages**, then press **Create** (or **Start creating**). Ticks here apply to the two default presets (*Default SEZOY* and *Default Standard Setup*); custom presets keep their own app lists.

### Zero-touch setup

1. Open **Unattend Generator**, configure the install and press **Save Preset**.
2. Open **Deployment Profiles**, create a profile that points to that preset, with hardware conditions and a priority order.
3. Attach presets to ISOs in Step 2, then press **Create**.

Booted clients pick the first matching profile and install without a click.

---

## Network boot and Wi-Fi

### DHCP modes (Settings → DHCP)

| Mode | Behavior | Use it when |
|---|---|---|
| **ProxyDHCP** (default) | Does not lease IP addresses. It answers PXE and HTTP boot requests and points clients to boot files while your router keeps leasing addresses. | Normal LAN with an existing router or DHCP server |
| **Full DHCP** | Leases addresses to every client on the selected adapter (default pool `.100` to `.250`) and supplies router and DNS. It does not detect conflicts. | Direct cable, isolated switch or private lab only. Never place it beside another DHCP server |
| **External DHCP** | SEZOY does not lease addresses. You configure the existing router or DHCP server with the boot server address and boot file name. | Managed networks where the router stays in control |

- The address pool, router address and name server are set in **Settings → DHCP**. Invalid ranges are rejected with a clear message.
- **Wi-Fi AP Boot always uses Full DHCP** for wireless clients (`192.168.137.x` on Windows), even when the wired network uses ProxyDHCP. Plan that subnet separately.

<details>
<summary><strong>Video: Network settings, DHCP and Wi-Fi (3:31)</strong></summary>

<a href="videos/network-settings-and-wifi_en.mp4"><img src="videos/previews/network-settings-and-wifi.gif" alt="Network settings, DHCP and Wi-Fi"></a>

English: [watch](videos/network-settings-and-wifi_en.mp4) · [subtitles](videos/subtitles/network-settings-and-wifi_en.srt)  
Tiếng Việt: [xem](videos/network-settings-and-wifi_vi.mp4) · [phụ đề](videos/subtitles/network-settings-and-wifi_vi.srt)

</details>

### Wi-Fi AP Boot

- The host broadcasts SSID `SEZOY_Boot` with password `00000000` by default. Change both in **Settings → WiFi Network** before using it in a public or crowded place.
- Clients receive addresses from SEZOY's wireless Full DHCP, then load boot files over Wi-Fi.
- The client needs **UEFI HTTP Boot** support, and the server needs an access-point-capable Wi-Fi card. Legacy PXE over Wi-Fi is not supported.
- **Settings → WiFi Network** has a master switch, on by default. Wired and wireless clients can be served at the same time; the access point uses its own subnet while the wired connection stays the main path.
- Windows needs the optional **WinDivert** add-on for Wi-Fi AP Boot. Wired PXE and HTTP Boot never need it. Wi-Fi AP Boot is experimental on Linux; test one machine first.

### Boot method, Secure Boot and ISO access

- **UEFI boot method:** `auto` (default), `SNP-only` or `Full iPXE`. Legacy BIOS always receives the legacy boot file. You can pin a method per machine by MAC. A machine that fails three network boots in a row switches itself to `Full`.
- **Unsigned Linux ISO with Secure Boot on:** enroll the kernel fingerprint once through the MOK screen (`M`, enroll hash from disk, reboot). After a firmware update or reset, clear the server-side mark in **Dashboard → Clients → Clear MOK hints** and enroll again.
- **Disk space:** clients read ISOs in pieces over the network. For each Windows ISO, SEZOY prepares one boot file (usually a few hundred MB). Do not move or delete an ISO while clients are booting.
- **Browse ISO contents:** open `https://localhost:5893/isos` (or `https://<server-ip>:5893/isos`) to browse folders, search files, download individual files or copy direct links.
  - Direct file URL: `http://<server-ip>:6824/iso/<position>/<file-path>`
  - Whole ISO: `http://<server-ip>:6824/mount_iso/<position>/<name>`
  - Update package: `https://<server-ip>:5893/api/packages/download/<file>`

---

## Unattended Windows setup

Configure the install once on the server; every target machine receives the same procedure.

### Presets

A preset bundles every Windows setup answer under one name: language, account, disk layout, skipped screens and apps. **Default SEZOY** is the main preset; **Default Standard Setup** follows Microsoft Setup. Create dedicated presets for groups of machines, save, load, update or delete them, and export XML to inspect what a machine will receive. The validation panel flags problems such as duplicate accounts or missing domain information.

The preset controls three parts of the install:

- **System settings** before Windows first starts: privacy, data collection limits, OEM registration, search and sync.
- **Windows setup** answers: accounts, automatic sign-in, skipped setup screens, preinstalled app removal and first sign-in commands.
- **The app list** the installer reads to decide whether the post-install app stage runs.

### Deployment Profiles

A profile contains hardware conditions, one preset and a priority number. At boot, clients send their hardware details. The server walks profiles from highest priority down and applies the first match. A machine that matches nothing falls through to the default profile at the end.

Conditions include manufacturer, product model, CPU, RAM and disk ranges, MAC prefix, PCI vendor and device, and IP range. **Test Match** simulates a machine before you boot real hardware.

<details>
<summary><strong>Video: Profiles, unattended setup and app catalog (4:09)</strong></summary>

<a href="videos/profiles-and-unattended_en.mp4"><img src="videos/previews/profiles-and-unattended.gif" alt="Profiles, unattended setup and app catalog"></a>

English: [watch](videos/profiles-and-unattended_en.mp4) · [subtitles](videos/subtitles/profiles-and-unattended_en.srt)  
Tiếng Việt: [xem](videos/profiles-and-unattended_vi.mp4) · [phụ đề](videos/subtitles/profiles-and-unattended_vi.srt)

</details>

### Auto Disk Selection (SEZOY mode only)

| Rule | Picks |
|---|---|
| **No automatic choice** | Shows the manual disk choice screen |
| **FIRST** | Disk with the lowest ID |
| **MAX / MIN** | Largest or smallest disk |
| **CLOSEST** | Disk whose size is closest to the value you enter |
| **DISKID** | One exact disk ID |

Automatic mode repartitions the chosen disk and overwrites it without asking again. Check the rule before enabling it; for a one-off machine, choose the disk manually.

### Setup screens, privacy and network bypass

- Hide OEM registration, forced online-account screens (including Windows 11 24H2 and later) and Wi-Fi setup screens so the install uses a local account.
- Privacy options applied before Windows starts: basic diagnostic data, advertising ID off, SmartScreen off, search suggestions off, OneDrive sync off and Cortana off.
- A two-layer network bypass lets setup finish with a local account and no Internet. The optional **Prevent automatic BitLocker device encryption** avoids recovery-key trouble on virtual machines and lab hardware.
- **Account:** custom name and password, or the built-in Administrator account. The account is created temporarily with administrator rights for post-install apps, then moved to the group you chose. Maximum 20 characters, no trailing dot, and avoid reserved names (`Administrator`, `Guest`, `System`). Forbidden characters: `/ \ [ ] : ; | = , + * ? < > "`.
- **Remove preinstalled apps:** runs at first sign-in. Notepad, Calculator, Paint and Snipping Tool are protected unless **Allow removing Essential apps** is ticked. On Windows 11 24H2 and later, removal can fail or Windows Update may reinstall them; test one machine first.
- **Disk layout (Microsoft Setup mode):** partition types ESP, MSR, Windows, Recovery and Data; quick UEFI and Legacy presets; Data Images (`secondary.wim`) need a target partition, source image path and image index. Keep Recovery at the end of the disk.
- **Windows 11 hardware-requirement bypass (Microsoft Setup only):** skip TPM 2.0, Secure Boot, RAM, disk space, CPU core count, OS-disk size, display size, WinSAT and compatibility exchange. SEZOY mode skips these checks entirely.

### Script phases

| Stage | When it runs | Rights | Best for |
|---|---|---|---|
| **System** | First Windows boot, before setup screens | System (highest) | Drivers, system settings, shared configuration files |
| **DefaultUser** | Same first boot | New-user template | Configuration inherited by every account created later |
| **UserOnce** | Exactly once at each account's first sign-in | That account | Activation, background tasks, cleanup |
| **FirstLogon** | After setup screens, when the user signs in | The signed-in user | Per-user configuration and deployment checks |

A script in the wrong stage can fail silently. Match the job to the rights it needs.

---

## Apps and drivers

### Apps installed after Windows

- **WinGet** installs at first sign-in through one of three methods: **AppX** (full WinGet app, most complete), **PowerShellGet** (slower, works on Windows Server 2022 and is auto-detected) and **Portable** (reduced features). SEZOY verifies each package. The target needs a network at this stage; a fully offline install skips it.
- **Microsoft Update Catalog:** search patches by KB number, classify them as security, critical, regular or rollup, and add them to the install offline so the machine has them from first boot.
- **Custom Catalog:** your own installers with mandatory checksum verification, saved install arguments, tags and dependency order. Apps install with system rights, so add only packages reviewed by an administrator.

### Drivers

- **Required packs:** disk drivers (AHCI, NVMe, RAID) so WinPE can see the disk, a combined driver database, and Wi-Fi drivers for laptops that boot over Wi-Fi. SEZOY downloads missing required packs automatically.
- **Recommended:** USB 3.0 and 3.1, touchpad and Wi-Fi packs for better compatibility.
- Download packs in **Settings → Drivers** (select all, with progress per pack) before creating devices. During install, SEZOY sends only the drivers that match the target's hardware, then installs the rest at first sign-in. This keeps unrelated drivers out of RAM and speeds up WinPE boot.

---

## Diagnostics, monitoring and remote control

### Hardware diagnostics (TekDT HWDiag)

The **TekDT HWDiag** Live Linux toolkit boots from a Linux ISO with no operating system installed. It tests keyboard, speakers, microphone, CPU, disk SMART and read/write, RAM (memtest86+), display colors and brightness, and Ethernet or Wi-Fi. It supports **Live Injection**: extra tool bundles in Ventoy or iVentoy archive format, with a `sysroot` folder at the archive root. Enable the diagnostic ISO in **Step 2 → ISO List** and diagnose before installing.

### Monitoring dashboard

- From another machine: `https://<server-ip>:5893/monitor`
- On the server: `https://127.0.0.1:5893/dashboard/monitor`
- Over SEZOY Wi-Fi: `https://192.168.137.1:5893/monitor`

Each client shows a live screen image, MAC and IP address, current status (connected, preparing, installing) and stage completion percentages.

### Remote control, commands and logs

- **In WinPE:** full-screen browser control, with nothing to install on the client.
- **Inside Windows:** SEZOY installs a small helper that waits for commands. Every connection shows a consent prompt to the client user ("Allow this remote connection?"). Declining cancels it immediately. Persistence is **once** (removed after restart) or **ask again at every boot**.
- **Commands:** shut down or restart, Continue (resume paused WinPE), a custom command line, and **Get File** (fetch a text or log file from the client, up to 2000 lines, default last 500).
- **Logs:** **Status Logs** record state history, time, progress and messages. **Error Logs** record failure details. Check the error log before retrying.

---

## Backup, reports and API keys

<details>
<summary><strong>Video: Monitor, logs, reports and backup (3:32)</strong></summary>

<a href="videos/monitor-logs-and-backup_en.mp4"><img src="videos/previews/monitor-logs-and-backup.gif" alt="Monitor, logs, reports and backup"></a>

English: [watch](videos/monitor-logs-and-backup_en.mp4) · [subtitles](videos/subtitles/monitor-logs-and-backup_en.srt)  
Tiếng Việt: [xem](videos/monitor-logs-and-backup_vi.mp4) · [phụ đề](videos/subtitles/monitor-logs-and-backup_vi.srt)

</details>

- **Backup and restore:** schedule automatic backups daily, weekly (recommended) or monthly; cap how many backups are kept; create manual backups. The database key is encrypted and stored with SEZOY. If the password file is not inside a backup, supply it manually during restore. Keep one backup copy off the server.
- **Reports and scale:** the dashboard shows total machines deployed, running tasks, system status, and each run's time, status and result. With boot media, ISOs, complete driver packs and accurate presets ready, SEZOY can install many machines at the same time; follow each machine and intervene on errors. The number of simultaneous clients depends on the license tier.
- **API access keys:** create keys in **Dashboard → Settings → API Keys**. Each key has its own allowed API areas and expiry; revoked keys stop working. Treat keys like passwords and revoke one immediately if it is exposed. SEZOY checks uploaded XML before using it.
- **Audit logs** record dashboard activity for later review.

---

## Internet mode

Internet mode delivers install and boot data over the Internet under your SEZOY account. The target machine does not need to be on the same LAN as a SEZOY server, and only ports **443 (HTTPS)** and **80 (HTTP)** are used.

Two ways to carry the device:

- **Write directly to the target machine's internal disk.** Use this when you are on site; from the next boot the machine enters SEZOY without a USB stick.
- **Use a prepared USB stick.** Each stick carries its own access code and works only on the one machine registered to it.

The target machine must stay online for the whole Windows install or Linux boot. If the connection drops, reconnect and run again from the start with the same device.

<details>
<summary><strong>Video: Internet mode and technician account (3:04)</strong></summary>

<a href="videos/internet-mode_en.mp4"><img src="videos/previews/internet-mode.gif" alt="Internet mode and technician account"></a>

English: [watch](videos/internet-mode_en.mp4) · [subtitles](videos/subtitles/internet-mode_en.srt)  
Tiếng Việt: [xem](videos/internet-mode_vi.mp4) · [phụ đề](videos/subtitles/internet-mode_vi.srt)

</details>

### Technician account and Technician Area

1. Open <https://tekdt.org/saas> and go to **Technician Area**.
2. Register with your provider code, account name, password, email and phone number, or sign in with an existing account.
3. Issue an access code for each customer machine with a memorable label. **The boot code is shown once.** Save it before leaving the page.
4. Check your quota at the top (issued machines and allowed limit). Ask your provider to raise it if needed. Revoke machines no longer in use to free quota.

### What you need

- A computer running **SEZOY Creator**: Windows 10 or later, or Linux. It needs administrator rights when writing to a real disk.
- A technician SEZOY account.
- A target device: a blank USB stick, an external disk or the internal disk of the target machine.
- Internet at the install site.

### Create a boot device with SEZOY Creator

**SEZOY Creator** makes Internet-mode boot devices. Download it from <https://tekdt.org/download>. Its web interface runs only on the local machine and does not open to the network.

Supported output: UEFI with Secure Boot and Legacy BIOS, GPT or MBR, FAT32, exFAT, NTFS or ext4, target architecture x86_64 or ARM64, created from Windows or Linux.

Sign in first, then complete four steps:

1. **Pick a disk:** USB stick, external disk or the target internal disk. A disk that holds the running operating system is never reformatted; Creator only adds files.
2. **Configure:** partition table, data partition format, target architecture and disk label. Creator downloads missing boot files.
3. **Confirm:** tick both confirmation boxes. Changing the disk or any option clears them.
4. **Create:** Creator issues a new access code by default. To reuse a device for an old machine, pick that machine's old code (marked "already registered"). Wait for completion.

Writing a whole disk erases everything on it. Check the selected disk before you start.

<details>
<summary><strong>Video: Create an Internet boot device with SEZOY Creator (2:38)</strong></summary>

<a href="videos/sezoy-creator_en.mp4"><img src="videos/previews/sezoy-creator.gif" alt="Create an Internet boot device with SEZOY Creator"></a>

English: [watch](videos/sezoy-creator_en.mp4) · [subtitles](videos/subtitles/sezoy-creator_en.srt)  
Tiếng Việt: [xem](videos/sezoy-creator_vi.mp4) · [phụ đề](videos/subtitles/sezoy-creator_vi.srt)

</details>

### Boot the target machine

**Install Windows**

1. Plug in the USB stick, unless you wrote to the internal disk.
2. Power on and open the boot-device menu (often F12, F11 or Esc). Choose the USB entry, or the SEZOY entry on the internal disk.
3. On the SEZOY install screen, connect Ethernet or Wi-Fi and let the machine connect.
4. Run the Windows install and keep the machine powered and connected.
5. When it finishes, remove the USB stick and restart. The machine boots the new Windows from its internal disk.

**Boot Linux**

Plug in the stick or pick the Linux entry on the internal disk, connect the network on the SEZOY screen, and enter the SEZOY Linux environment to inspect disk, memory and network before installing Windows. Data is fetched over the Internet, so keep the connection up.

### What happens on the target machine

SEZOY downloads a small helper onto the target machine when it boots over the Internet. The helper carries the install and boot data over ports 443 and 80 and keeps the connection alive. You install and configure nothing; SEZOY chooses the right version for the target architecture.

<details>
<summary><strong>Video: Booting over the Internet (2:12)</strong></summary>

<a href="videos/internet-boot_en.mp4"><img src="videos/previews/internet-boot.gif" alt="Booting over the Internet"></a>

English: [watch](videos/internet-boot_en.mp4) · [subtitles](videos/subtitles/internet-boot_en.srt)  
Tiếng Việt: [xem](videos/internet-boot_vi.mp4) · [phụ đề](videos/subtitles/internet-boot_vi.srt)

</details>

### One access code per machine

Each USB stick or disk carries its own access code, and that code opens only on the machine registered to it. Carrying a stick to another machine will not boot. Reinstalling Windows erases old boot partitions, and a lost or broken stick is gone too. To reuse a device for the **same** machine, write it again with that machine's old code in Creator Step 4. For a different machine, create a new device with a new code.

### Internet-mode quick fixes

| Symptom | Fix |
|---|---|
| USB stick missing from the boot menu | Try another port, confirm creation finished, and with Secure Boot on choose the UEFI entry |
| Stick will not boot another machine | Each device is registered to one machine; create or rewrite it with that machine's own code |
| Connection drops during install or boot | Reconnect and run again from the start with the same device; there is no need to remake it |
| Stick broken or lost | Make a new stick and pick the machine's old access code at Step 4 |
| Out of device creations | Check the remaining quota in Creator's account menu and ask your provider to raise it |
| Forgotten account password | Use the forgot-password path for your SEZOY account, or ask your provider |

---

## Licenses and updates

SEZOY licenses one server machine in three tiers:

- **FREE** is the built-in trial. Open the app and it runs without a key request. Limits: at most **8000 hours** of runtime and at most **2 client machines booting at the same time**; a third is blocked with a trial notice. The **first 30 days** run like ENTERPRISE; after that the limits apply. FREE is a trial. For production fleets, use PRO or ENTERPRISE.
- **PRO** and **ENTERPRISE** are issued by TekDT against a machine's identity code. ENTERPRISE opens every advanced Settings area: password, API keys, Wi-Fi hotspot, internal DHCP and automatic backup. Language, Drivers, Update and About work on every tier.

- **Machine fingerprint:** **Settings → About → Machine Fingerprint**. Send it to TekDT for a license or upgrade. Swapping the motherboard or another core component can change the code; ask TekDT to reissue the license.
- **First activation** needs a network connection. Later runs work offline.
- **Update:** **Settings → Update** checks automatically when opened online, or press **Check for updates**. Choose the **Beta** or **Stable** channel. The package is `.MSI` on Windows or `.DEB` on Debian-family Linux. The screen shows download progress, speed and size, installs automatically after download, and verifies integrity before applying.
- **Support:** when online, the support widget in Settings includes your machine identity code, version and license tier in messages. Offline it hides.

---

## Security and system changes

SEZOY turns a server machine into a network deployment server. Every change follows from three jobs: clients network-boot, read ISO content from the server's network disk, and open the dashboard over HTTPS.

| Component | What SEZOY changes | Why | Undo |
|---|---|---|---|
| **HTTPS certificate** | Installs this machine's self-signed certificate into the Windows trust store | Browsers and app downloaders trust `https://...:5893` | Remove it from the trusted root store (`CN=TekDT Server`) |
| **Wi-Fi helper** | Optional **WinDivert** component, installed with your consent; it inspects only boot-related address requests | Clients boot over Wi-Fi while Windows shares the connection | The filter releases when the server stops; remove it in the Remove tab |
| **Firewall** | Adds rules carrying SEZOY's name for its own program | Dashboard, downloads and remote screens accept inbound connections | Only rules with SEZOY's exact name are touched |
| **Network disk** | Clients read the original ISO in pieces over the network; no shared folders | On-demand reads without copying ISOs | Connections end when Boot Server stops |

- **Server certificate:** the HTTPS certificate belongs to this server only and cannot issue certificates for other domain names. Anyone holding its key file can impersonate the server's addresses, so guard it like a password.
- **Key backup:** SEZOY stores the HTTPS key in its encrypted vault. After you confirm the backup, you may delete the disk copy and SEZOY restores it when needed. Overwriting the key file outside SEZOY is detected and restored from the vault.
- **Linux:** SEZOY does not use the Windows trust store or WinDivert. Key files live in `/opt/sezoy/Keys/`. The installer opens the `ufw` ports SEZOY needs; `45585/UDP` is never opened automatically.
- **On a newly installed client:** the server certificate is trusted for app downloads, one-time self-removing tasks install selected apps, and a helper waits for remote-control commands. Inside Windows, remote control always requires the client user's consent.
- **What SEZOY never does:** it does not add an extra server autostart service, modify original ISOs during normal deployment, decrypt traffic, impersonate other machines with the packet filter, or issue certificates for other domains.
- **Known limits:** uninstalling SEZOY does not remove the trust-store certificate or firewall rules automatically, and WinDivert files are not removed automatically yet. Browsers with their own trust store may still warn about the certificate. Vault backups are not automatic, so schedule backups. The trial license key is shared across trial installs; the HTTPS key is not.
- **Quick check:** **Settings → About → Prepare environment** shows the status of the certificate, firewall rules, ports and Wi-Fi helper step by step.

---

## Common problems

| Symptom | Check in order |
|---|---|
| No boot menu | Right boot source (network entry, remove leftover USB); Boot Server running on the correct NIC; pin boot method back to `auto` after three failures; swap port or test another machine |
| Client loads WinPE but never connects | Boot Server reachable from another machine; firewall ports open (on Linux open `45585` manually); client and server on the same subnet; restart the client after the server IP changes |
| Install disk not visible | Disk driver pack downloaded in Settings → Drivers; disk visible in firmware with matching RAID or AHCI mode; VM disk and controller attached; test another disk if hardware is suspect |
| Secure Boot blocks an unsigned Linux ISO | Enroll the kernel fingerprint once through MOK; signed ISOs boot directly; after a firmware update, clear the server-side MOK hint and enroll again |
| Windows 11 refuses TPM, RAM or CPU (Microsoft Setup) | Enable the hardware-requirement bypass group in the preset; SEZOY mode skips these checks, so recheck its preset |
| Stuck on first-run setup screens | Fix preset validation errors; enable network and online-account bypass; hide OEM and Wi-Fi screens; check local account naming rules |
| Selected apps missing | Target has network at first sign-in; the app is part of the machine's preset (Step 3 ticks affect only default presets); patches applied; custom package checksum matches |
| Remote control black or cancelled immediately | Reopen the full-screen window for WinPE; inside Windows the client user must accept the consent prompt; after a reboot in `once` mode start a new session; confirm the machine is online |
| Browser warns about the certificate | Complete one server restart cycle after first install; allow trust-store install at first launch; server address changed (self-created certificates recreate, your own key does not); another browser may use its own store |
| Machine errors midway | Read that machine's Error Log first; fetch the detailed log tail with Get File; fix one cause and retry one test machine; repeated hardware errors call for HWDiag |

More symptoms and step-by-step fixes are in <https://tekdt.org/docs> under **Common problems**.

---

## Video guides

Ten short videos walk through SEZOY from installation to Internet mode. Every video has an English version and a Vietnamese version on the same picture timeline. Subtitles (`.srt` and `.vtt`) sit in `videos/subtitles/` with the same file name as the video.

| Video | Length | English | Tiếng Việt |
|---|---|---|---|
| Trailer: one dashboard for USB, network and Internet installs | 0:56 | [Watch](videos/trailer_en.mp4) | [Xem](videos/trailer_vi.mp4) |
| What SEZOY does | 2:11 | [Watch](videos/what-is-sezoy_en.mp4) | [Xem](videos/what-is-sezoy_vi.mp4) |
| Install and first run | 3:15 | [Watch](videos/install-and-first-run_en.mp4) | [Xem](videos/install-and-first-run_vi.mp4) |
| Network settings, DHCP and Wi-Fi | 3:31 | [Watch](videos/network-settings-and-wifi_en.mp4) | [Xem](videos/network-settings-and-wifi_vi.mp4) |
| Create a USB stick and boot over the network | 2:45 | [Watch](videos/usb-and-network-boot_en.mp4) | [Xem](videos/usb-and-network-boot_vi.mp4) |
| Profiles, unattended setup and app catalog | 4:09 | [Watch](videos/profiles-and-unattended_en.mp4) | [Xem](videos/profiles-and-unattended_vi.mp4) |
| Monitor, logs, reports and backup | 3:32 | [Watch](videos/monitor-logs-and-backup_en.mp4) | [Xem](videos/monitor-logs-and-backup_vi.mp4) |
| Internet mode and technician account | 3:04 | [Watch](videos/internet-mode_en.mp4) | [Xem](videos/internet-mode_vi.mp4) |
| Create an Internet boot device with SEZOY Creator | 2:38 | [Watch](videos/sezoy-creator_en.mp4) | [Xem](videos/sezoy-creator_vi.mp4) |
| Booting over the Internet | 2:12 | [Watch](videos/internet-boot_en.mp4) | [Xem](videos/internet-boot_vi.mp4) |

The full guide (28 minutes, English and Vietnamese) is on the TekDT YouTube channel: <https://www.youtube.com/@TekDT-org>.

<details>
<summary><strong>Trailer preview</strong></summary>

<a href="videos/trailer_en.mp4"><img src="videos/previews/trailer.gif" alt="Trailer preview"></a>

</details>

### Music credits

Background music in the videos is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**: <https://creativecommons.org/licenses/by/4.0/>.

- "Deliberate Thought" by Kevin MacLeod (incompetech.com)
- "Wallpaper" by Kevin MacLeod (incompetech.com)
- "Inspired" by Kevin MacLeod (incompetech.com)

---

## Links

- Documentation: <https://tekdt.org/docs>
- Download: <https://tekdt.org/download>
- Releases: <https://github.com/tekdt/sezoybin/releases>
- YouTube: <https://www.youtube.com/@TekDT-org>
- Technician Area: <https://tekdt.org/saas>
- License terms: [`LICENSES/`](LICENSES/)
