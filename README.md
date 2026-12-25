<p align="center">
  <img src="logo-256.png" alt="SEZOY" width="128">
</p>

<h1 align="center">SEZOY</h1>

<p align="center"><strong>Windows deployment platform — one web dashboard for USB, LAN/WLAN, and Internet installs.</strong></p>

<p align="center"><strong>English</strong> | <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><a href="https://tekdt.org/docs">Documentation</a> · <a href="#video-guides">Video guides</a> · <a href="https://github.com/tekdt/sezoybin/releases">Releases</a> · <a href="#quick-start">Quick start</a></p>

---

## What SEZOY is

**SEZOY** is Windows deployment software by **TekDT**. It runs on one computer acting as the
server and is controlled entirely from a web browser. Reach for SEZOY when you install many
identical machines, or reinstall one machine on site without repeating the manual steps of a
hand-driven Windows setup.

SEZOY takes over three jobs:

1. **Getting the target machine into the install environment** — by USB stick, over your LAN or
   Wi-Fi, or over the Internet.
2. **Applying your prepared install configuration automatically** — instead of clicking through
   the Windows setup screens on the target machine.
3. **Letting you watch and check the target machine remotely** while it installs.

No fixed server hardware is required: any 64-bit Windows 10/11 machine can serve, and a
Debian-family Linux host is available in beta. The target machine needs nothing preinstalled.

> **Full reference documentation:** <https://tekdt.org/docs> — installation, every dashboard
> screen, Unattend/Profiles, drivers, Internet mode, security notes, and troubleshooting.

### Four things SEZOY is not

- **Not a rescue toolkit.** SEZOY prepares the Windows install environment; it does not bundle
  system-repair tools.
- **Not just a front-end for the Windows setup screens.** Some steps are organized SEZOY's own
  way, so the process can look different from a hand install — that is by design.
- **Not a very large enterprise deployment platform.** SEZOY serves technician teams, repair
  shops, and field work; it does not replace infrastructure-scale deployment systems.
- **Do not extrapolate from hand-install habits.** Follow each step's description in the docs;
  most differences from a manual install are explained in place.

### Three ways to get install data to a machine

| Route | Where the target machine is | How it boots |
|---|---|---|
| **USB drive** | Anywhere — no network needed | Boot from a USB disk created by SEZOY |
| **Your own network (LAN / WLAN)** | On the same local network or Wi-Fi access point | PXE / HTTP Boot from the SEZOY Boot Server |
| **Internet mode** | Anywhere with an Internet connection, not on your LAN | Prepared USB stick or internal disk; data travels over HTTPS 443 / HTTP 80 under your SEZOY account |

<details>
<summary><strong>Watch the trailer (E00, 56 s)</strong> — click the preview to play on GitHub</summary>

[![E00 trailer preview](videos/previews/E00_trailer.gif)](videos/E00_trailer_en.mp4)

- **English:** [E00_trailer_en.mp4](videos/E00_trailer_en.mp4) · [subtitles](videos/subtitles/E00_trailer_en.srt)
- **Tiếng Việt:** [E00_trailer_vi.mp4](videos/E00_trailer_vi.mp4) · [phụ đề](videos/subtitles/E00_trailer_vi.srt)

</details>

---

## Video guides

A complete 10-episode video series (E00–E09) walks through SEZOY from first install to Internet
mode. Every episode has **English** (primary) and **Vietnamese** versions on the same picture
timeline. Each video below is stored in this repository under [`videos/`](videos/README.md);
click a preview to open the full video, or use the direct links. Subtitles (`.srt` and `.vtt`)
are in [`videos/subtitles/`](videos/subtitles/).

| Episode | Topic | Length | English | Tiếng Việt |
|---|---|---|---|---|
| **E00** | Trailer: one platform, every deployment route | 0:56 | [Watch](videos/E00_trailer_en.mp4) | [Xem](videos/E00_trailer_vi.mp4) |
| **E01** | What is SEZOY? | 2:11 | [Watch](videos/E01_what-is-sezoy_en.mp4) | [Xem](videos/E01_what-is-sezoy_vi.mp4) |
| **E02** | Install & first run | 3:15 | [Watch](videos/E02_install-first-run_en.mp4) | [Xem](videos/E02_install-first-run_vi.mp4) |
| **E03** | Settings: network, DHCP modes, Wi-Fi | 3:31 | [Watch](videos/E03_settings-network-dhcp_en.mp4) | [Xem](videos/E03_settings-network-dhcp_vi.mp4) |
| **E04** | 3-step workflow: USB & Network Boot | 2:45 | [Watch](videos/E04_workflow-usb-network-boot_en.mp4) | [Xem](videos/E04_workflow-usb-network-boot_vi.mp4) |
| **E05** | Profiles, Unattend Generator & Catalog | 4:09 | [Watch](videos/E05_profiles-unattend-catalog_en.mp4) | [Xem](videos/E05_profiles-unattend-catalog_vi.mp4) |
| **E06** | Operations: Monitor, Logs, Reports & Backup | 3:32 | [Watch](videos/E06_operations-monitor-logs-reports_en.mp4) | [Xem](videos/E06_operations-monitor-logs-reports_vi.mp4) |
| **E07** | Internet mode & the `tekdt.org` technician account | 3:04 | [Watch](videos/E07_internet-mode-tekdt-saas_en.mp4) | [Xem](videos/E07_internet-mode-tekdt-saas_vi.mp4) |
| **E08** | `sezoy-creator`: create a boot device | 2:38 | [Watch](videos/E08_sezoy-creator-usb_en.mp4) | [Xem](videos/E08_sezoy-creator-usb_vi.mp4) |
| **E09** | Internet boot flow & Client Connector | 2:12 | [Watch](videos/E09_internet-boot-connector_en.mp4) | [Xem](videos/E09_internet-boot-connector_vi.mp4) |

> Videos are rendered at 1920×1080, 30 fps (H.264 + AAC). Background music is CC BY 4.0 by
> Kevin MacLeod — see [Video credits](#video-credits). The full-series cut (28:13, EN/VI) is
> published on the **TekDT** YouTube channel: <https://www.youtube.com/@TekDT-org>.

---

## Quick start

### 1. Install SEZOY on the server

Get the installer from the [**Releases**](https://github.com/tekdt/sezoybin/releases) page.

| Platform | Package | Notes |
|---|---|---|
| **Windows 10/11 x64** | `.msi` / `.exe` (full build) | Install per-user, then **run SEZOY as Administrator** — DHCP port 67 and TFTP port 69 need privileges |
| **Windows package managers** | WinGet, Chocolatey | The docs list the current package IDs |
| **Linux (beta, Debian family)** | `SEZOY-beta.deb` | `sudo apt install ./SEZOY-beta.deb`, then `sudo systemctl enable --now sezoy`; run as root |

- **First launch needs Internet** for one-time activation and tool downloads; after that SEZOY
  runs fully offline.
- The built-in **FREE** license works without a key request.
- Open the dashboard at **<https://localhost:5893/dashboard/>** (on the server) or
  `https://<server-ip>:5893/dashboard/` from another machine on the network.
- On Windows the first run asks on the server screen how to create the HTTPS certificate (your
  own key or a SEZOY-generated key) and whether to install it into the Windows trust store.
- On Linux, run as root (`sudo sezoy --no-delay` or the `sezoy` systemd unit). The first
  terminal start asks the same TLS question. For a headless service, place key material in
  `/opt/sezoy/Keys/` or set `SEZOY_TLS_AUTO=1`.

<details>
<summary><strong>Watch E02 — Install & first run (3:15)</strong></summary>

[![E02 install and first run](videos/previews/E02_install-first-run.gif)](videos/E02_install-first-run_en.mp4)

- **English:** [E02_install-first-run_en.mp4](videos/E02_install-first-run_en.mp4) · [subtitles](videos/subtitles/E02_install-first-run_en.srt)
- **Tiếng Việt:** [E02_install-first-run_vi.mp4](videos/E02_install-first-run_vi.mp4) · [phụ đề](videos/subtitles/E02_install-first-run_vi.srt)

</details>

### 2. Choose a deployment route

| Route | Pick it when |
|---|---|
| **USB Drive** | You want a bootable USB/disk that installs Windows directly, machine by machine |
| **Boot Server** | You want clients on your LAN or Wi-Fi to network-boot into the installer |
| **Internet mode** | The target machine is remote, with no SEZOY server on site; use a prepared USB stick or write directly to its internal disk |

See [The 3-step workflow](#the-3-step-workflow), [LAN & Wi-Fi deployment](#lan--wifi-deployment), and
[Internet mode](#internet-mode).

### 3. Ports the server uses

| Port | Protocol | Purpose |
|---|---|---|
| **67** | UDP | DHCP / ProxyDHCP |
| **69** | UDP | TFTP seed for PXE boot |
| **5893** | TCP (HTTPS) | Dashboard, API, API docs, update package downloads |
| **6824** | TCP (HTTP) | Network boot files, ISO files, ISO streaming |
| **3260** | TCP | Network disk for Windows installation clients |
| **10809** | TCP | Network disk for Linux boot clients |
| **45585** | UDP | Clients find the server again after its address changes (SEZOY does not open it itself; open it manually on Linux if needed) |

The dashboard always listens on `5893`; boot services listen on the adapter selected in Step 1.
Full details and firewall notes are in the [docs](https://tekdt.org/docs).

---

## The 3-step workflow

The web dashboard is a Single Page Application at `https://localhost:5893/dashboard/`. It
replaces the old desktop app and organizes deployment into three steps.

<details>
<summary><strong>Watch E04 — 3-step workflow, USB & Network Boot (2:45)</strong></summary>

[![E04 workflow preview](videos/previews/E04_workflow-usb-network-boot.gif)](videos/E04_workflow-usb-network-boot_en.mp4)

- **English:** [E04_workflow-usb-network-boot_en.mp4](videos/E04_workflow-usb-network-boot_en.mp4) · [subtitles](videos/subtitles/E04_workflow-usb-network-boot_en.srt)
- **Tiếng Việt:** [E04_workflow-usb-network-boot_vi.mp4](videos/E04_workflow-usb-network-boot_vi.mp4) · [phụ đề](videos/subtitles/E04_workflow-usb-network-boot_vi.srt)

</details>

### Step 1 — Boot Device (USB) or Boot Server (Network)

Only one mode is active at a time.

**USB Drive mode**

- Select a connected USB drive (an option shows all drives including internal disks — be careful).
- Drive structure: **GPT (UEFI)** or **MBR (Legacy BIOS)**; format: exFAT, NTFS, or FAT32.
- Fill unused space, remove unselected Windows editions, choose a boot theme, include only
  selected software.
- Auto disk selection: No, FIRST, MAX, MIN, CLOSEST, or DISKID (SEZOY route only).

**Boot Server mode**

- Pick the network adapter facing the client network. Tick **Show virtual adapters** only for
  VMware, Hyper-V, or other virtual NICs.
- PXE (TFTP) and HTTP Boot (TCP 6824) start together with the Boot Server.
- DHCP mode lives in **Settings → DHCP**: ProxyDHCP (default), Full DHCP, or External.
- **Wi-Fi AP Boot:** if no Ethernet adapter exists and the Wi-Fi card supports AP mode, SEZOY
  offers a Wi-Fi Access Point entry (Windows needs the optional WinDivert add-on; Linux uses
  `hostapd`/`iw`, beta).
- While the Boot Server is running, configuration is locked. Click **Stop Boot Server** to edit.

### Step 2 — ISO management (4 tabs)

| Tab | What it does |
|---|---|
| **ISO List** | Use ISOs already on your machine: add/remove, choose Windows editions, toggle the `tekdt-hwdiag-live-linux.iso` diagnostic image |
| **Microsoft download (Selenium)** | Pick edition → language → architecture and download genuine Windows 10/11 ISO (not Windows Server) |
| **Fido Script** (Windows host only) | Download multiple Windows versions via `pbatard/Fido`; hidden on Linux; avoid hammering Microsoft or it may throttle temporarily |
| **Linux Distro** (needs Internet) | Browse distro → edition → version from the SEZOY Linux catalog; Linux ISOs always boot with **Manual** install mode |

**Deployment modes when you select Windows editions**

| Mode | What happens at install time | When to use it |
|---|---|---|
| **SEZOY (Panther Drop-in)** — default, best-tested | The **SEZOY-OSD** WinPE module partitions the disk, applies the image with `DISM /Apply-Image` (`.wim` / `.esd`), pulls matching drivers, applies `offline-package.xml`, writes `panther-unattend.xml` to `C:\Windows\Panther\`, and supports Auto Disk Selection | Bulk, hands-off deployments configured in the Unattend Generator |
| **Microsoft Setup (Standard Setup)** | Hands over to the ISO's original `setup.exe`, with enhanced partitioning, full unattend XML, Data Image support, and Windows 11 hardware-check bypass | You specifically need Microsoft's setup flow or manual control; less tested in recent Windows builds |

> **USB = one mode per ISO (radio buttons).** **Boot Server = you may tick several modes**; each
> client's Deployment Profile decides which mode it uses when it boots.

Attach one preset to each Windows ISO in the install-mode column. An ISO with no preset stops
and waits for manual clicks at boot.

### Step 3 — Post-install apps (WinGet catalog)

Browse the native WinGet catalog on the dashboard (search, category filter, rescan, app cards),
tick packages in **Browse Catalog**, review them in **Selected Packages**, then press **Create**
(or **Start creating**). Apps ticked here apply only to the two default presets (*Default SEZOY*
and *Default Standard Setup*); custom presets keep their own app lists.

### Zero-touch path

1. Open **Unattend Generator**, configure the install, and **Save Preset**.
2. Open **Deployment Profiles**, create a profile pointing to that preset, with hardware
   conditions and a priority order.
3. Attach presets to ISOs in Step 2, then press **Create**.

Booted clients pick the first matching profile and install without a click.

---

## What SEZOY can do

| Capability | What it gives you |
|---|---|
| **USB deployment** | Bootable USB/disk with GPT/MBR, exFAT/NTFS/FAT32, boot themes, edition stripping, auto disk selection |
| **Network boot** | PXE + HTTP Boot server over LAN, Wi-Fi AP Boot, ProxyDHCP/Full DHCP/External DHCP, per-machine boot-method pinning |
| **ISO management** | Existing ISOs, Microsoft Selenium downloads, Fido script, Linux distro catalog, ISO browsing/downloading in the browser |
| **Automated Windows install** | Two-file unattend (`offline-package.xml` + `panther-unattend.xml`), presets, profiles, Test Match sandbox, Auto Disk Selection |
| **Apps after install** | WinGet catalog, Microsoft Update Catalog patches by KB, custom internal packages with checksum verification |
| **Drivers** | Required/recommended driver packs; clients report hardware and receive only matching drivers during install, then any remaining drivers at first sign-in |
| **Diagnostics** | TekDT HWDiag Live Linux toolkit (CPU, RAM, disk SMART + read/write, display, keyboard/sound/mic, network) plus Live Injection bundles |
| **Monitoring & remote control** | Live progress, screen view and control, WinPE full-screen control, consent prompt inside Windows, commands, file fetch, status/error logs |
| **Operations** | Deployment reports, audit logs, scheduled backup/restore, API access keys, update channels |
| **Internet mode** | Remote Windows install and Linux boot over 443/80, technician accounts, per-machine access codes, open-source `sezoy-creator` |
| **Windows or Linux host** | Full Windows build; Debian-family Linux `.deb` beta with network boot and installation support |

<details>
<summary><strong>Watch E01 — What is SEZOY? (2:11)</strong></summary>

[![E01 what is SEZOY preview](videos/previews/E01_what-is-sezoy.gif)](videos/E01_what-is-sezoy_en.mp4)

- **English:** [E01_what-is-sezoy_en.mp4](videos/E01_what-is-sezoy_en.mp4) · [subtitles](videos/subtitles/E01_what-is-sezoy_en.srt)
- **Tiếng Việt:** [E01_what-is-sezoy_vi.mp4](videos/E01_what-is-sezoy_vi.mp4) · [phụ đề](videos/subtitles/E01_what-is-sezoy_vi.srt)

</details>

---

## LAN & Wi-Fi deployment

### DHCP modes (Settings → DHCP)

| Mode | Behavior | Use it when |
|---|---|---|
| **ProxyDHCP** (default) | Does not hand out IP addresses; answers PXE/HTTP boot requests and points clients to boot files. Your router keeps leasing addresses. | Normal LAN with an existing router/DHCP server |
| **Full DHCP** | Leases addresses to every client on the selected adapter (default pool `.100–.250`) and supplies router/DNS. It does not detect conflicts. | Direct cable, isolated switch, or private lab network only — **never beside another DHCP server** |
| **External DHCP** | SEZOY does not lease addresses. You configure the existing router/DHCP server with the boot server address and boot file name. | Managed network where the router must stay in control |

- Address pool, router address, and name server are configured in **Settings → DHCP**, not in
  Step 1. Invalid ranges are rejected with a clear message.
- **Wi-Fi AP Boot always uses Full DHCP** for wireless clients (`192.168.137.x` on Windows), even
  if the wired network uses ProxyDHCP. Plan that subnet separately.

<details>
<summary><strong>Watch E03 — Settings, network & DHCP (3:31)</strong></summary>

[![E03 settings network DHCP preview](videos/previews/E03_settings-network-dhcp.gif)](videos/E03_settings-network-dhcp_en.mp4)

- **English:** [E03_settings-network-dhcp_en.mp4](videos/E03_settings-network-dhcp_en.mp4) · [subtitles](videos/subtitles/E03_settings-network-dhcp_en.srt)
- **Tiếng Việt:** [E03_settings-network-dhcp_vi.mp4](videos/E03_settings-network-dhcp_vi.mp4) · [phụ đề](videos/subtitles/E03_settings-network-dhcp_vi.srt)

</details>

### Wi-Fi AP Boot (HTTP Boot over Wi-Fi)

- The host broadcasts SSID **`SEZOY_Boot`** with password **`00000000`** by default. Change both
  in **Settings → WiFi Network** before using it in a public or crowded place.
- Clients receive addresses from SEZOY's Full DHCP for wireless clients, then load boot files
  over Wi-Fi.
- Requires **UEFI HTTP Boot** support on the client and an access-point-capable Wi-Fi card on
  the server. **Legacy PXE over Wi-Fi is not supported** — PXE needs a wired NIC.
- **Settings → WiFi Network** has a master switch (on by default). Wired and wireless clients
  can be served at the same time; the access point uses its own subnet while the wired
  connection stays the main path.
- Windows requires the optional **WinDivert** add-on for Wi-Fi AP Boot; wired PXE/HTTP Boot
  never needs it. Linux uses `hostapd` + `iw` (experimental/beta; test with one machine first).

### Boot method, MOK, storage & ports

- **UEFI boot method:** `auto` (default), `SNP-only`, or `Full iPXE`; Legacy BIOS always gets
  the legacy boot file. You can pin a method per machine by MAC, and a machine that fails three
  network boots in a row switches itself to `Full`.
- **Unsigned Linux ISO with Secure Boot on:** SEZOY enrolls the kernel fingerprint once via the
  MOK enrollment screen (`M` → enroll hash from disk → reboot). If firmware was updated/reset,
  clear the server-side mark in **Dashboard → Clients → Clear MOK hints** and enroll again.
- **Disk space:** clients read ISOs in pieces over the network. For each Windows ISO, SEZOY
  extracts one boot file (usually a few hundred MB) into `OutputDrivers`. Do not move or delete
  an ISO while clients are booting.
- **Service ports:** `5893` HTTPS dashboard/API, `6824` HTTP boot/ISO files, `3260` Windows
  network disk, `10809` Linux network disk, plus background `67/69` UDP and optional `45585` UDP.
  SEZOY adds firewall rules for its own program on Windows; the Linux installer opens ports when
  `ufw` is present (open `45585` manually when needed).
- **Browse ISO contents:** open `https://localhost:5893/isos` (or `https://<server-ip>:5893/isos`)
  to browse folders, search files, download individual files, or copy direct links. Direct file
  URL: `http://<server-ip>:6824/iso/<position>/<file-path>`. Whole ISO:
  `http://<server-ip>:6824/mount_iso/<position>/<name>`. Update package:
  `https://<server-ip>:5893/api/packages/download/<file>`.

---

## Automated Windows installation (Unattend Generator)

Configure once on the server; every target machine receives the same procedure.

### What gets generated

| File | Stage | Contains |
|---|---|---|
| **`offline-package.xml`** | WinPE / `offlineServicing`, before Windows first boots | System settings: privacy, data collection limits, OEM registration, search, sync |
| **`panther-unattend.xml`** | Windows setup (specialize + oobeSystem) | Accounts, automatic sign-in, skipped setup screens, bloatware removal, first-sign-in commands |
| **`applications_manifest.json`** | Read by WinPE | The selected post-install app list; determines whether the app step is needed |

### Presets

A preset bundles every Windows setup answer under one name: language, account, disk layout,
skipped screens, apps. **Default SEZOY** is the main route; **Default Standard Setup** follows
Microsoft Setup. Create dedicated presets for fleets, save/load/update/delete, and export XML to
inspect what a machine will receive. The validation panel flags problems such as duplicate
accounts or missing domain information — fix them before running.

### Deployment Profiles

A profile = **hardware conditions + one preset + priority number**. At boot, clients send their
hardware details; the server walks profiles from highest priority down and applies the first
match. A machine matching nothing falls through to the default profile at the end. Conditions
include manufacturer, product model, CPU, RAM/disk ranges, MAC prefix, PCI vendor/device, and IP
range. **Test Match** lets you simulate a machine before booting a real one.

<details>
<summary><strong>Watch E05 — Profiles, Unattend Generator & Catalog (4:09)</strong></summary>

[![E05 profiles unattend catalog preview](videos/previews/E05_profiles-unattend-catalog.gif)](videos/E05_profiles-unattend-catalog_en.mp4)

- **English:** [E05_profiles-unattend-catalog_en.mp4](videos/E05_profiles-unattend-catalog_en.mp4) · [subtitles](videos/subtitles/E05_profiles-unattend-catalog_en.srt)
- **Tiếng Việt:** [E05_profiles-unattend-catalog_vi.mp4](videos/E05_profiles-unattend-catalog_vi.mp4) · [phụ đề](videos/subtitles/E05_profiles-unattend-catalog_vi.srt)

</details>

### Auto Disk Selection (SEZOY route only)

| Rule | Picks |
|---|---|
| **No automatic choice** | Show the manual disk-choice screen |
| **FIRST** | Disk with the lowest ID |
| **MAX / MIN** | Largest / smallest disk |
| **CLOSEST** | Disk whose size is closest to the value you enter |
| **DISKID** | One exact disk ID |

> **Warning:** automatic mode repartitions the chosen disk and overwrites it without asking
> again. Double-check before enabling it; for one-off machines, choose the disk manually.

### Setup screens, privacy & network bypass

- Hide OEM registration, forced online-account screens (including Windows 11 24H2+), and Wi-Fi
  setup screens so the install uses a local account.
- Privacy options applied in WinPE: basic diagnostic data, advertising ID off, SmartScreen off,
  search suggestions off, OneDrive sync off, Cortana off — with a fallback layer if the main
  layer fails.
- **Two-layer network bypass** lets setup finish with a local account and no internet; optional
  **Prevent automatic BitLocker device encryption** avoids recovery-key trouble on VMs/labs.
- **Account:** custom name/password or built-in Administrator. The account is created
  temporarily with administrator rights for post-install apps, then demoted to the group you
  chose. Max 20 characters, no trailing dot, and avoid reserved names (`Administrator`, `Guest`,
  `System`, …); forbidden characters: `/ \ [ ] : ; | = , + * ? < > "`.
- **Remove preinstalled apps:** runs at first sign-in; Notepad, Calculator, Paint, and Snipping
  Tool are locked unless **Allow removing Essential apps** is ticked. On Windows 11 24H2+,
  removal can fail or Windows Update may reinstall them — test one machine first.
- **Disk layout (Microsoft Setup route):** partition types ESP, MSR, Windows, Recovery, Data;
  quick UEFI/Legacy presets; Data Images (`secondary.wim`) need target partition, source image
  path, and image index; keep Recovery at the end of the disk.
- **Windows 11 hardware-requirement bypass (Microsoft Setup only):** skip TPM 2.0, Secure Boot,
  RAM, disk space, CPU core count, OS-disk size, display size, WinSAT, compatibility exchange.
  The SEZOY route skips those checks entirely.

### Script phases

| Stage | When it runs | Rights | Best for |
|---|---|---|---|
| **System** | First Windows boot, before setup screens | System (highest) | Drivers, system settings, shared config files |
| **DefaultUser** | Same first boot | New-user template | Configuration inherited by every account created later |
| **UserOnce** | Exactly once at each account's first sign-in | That account | Activation, background tasks, cleanup |
| **FirstLogon** | After setup screens, when the user signs in | The signed-in user | Per-user configuration and deployment verification |

Picking the wrong stage fails silently — match the job to the rights it needs.

---

## Apps & drivers

### Apps installed automatically after Windows

- **WinGet** (installed at first sign-in): three methods — **AppX** (full WinGet app, most
  complete), **PowerShellGet** (slower; works on Windows Server 2022, auto-detected), and
  **Portable** (reduced features). Every package is integrity-checked. **The target needs a
  network at this stage**; a fully offline install skips it.
- **Microsoft Update Catalog:** search patches by KB number, classify as security/critical/
  regular/rollup, and bake them into the install offline so the machine has them from first boot.
- **Custom Catalog:** your own installers with mandatory checksum verification, pre-defined
  install arguments, tags, and dependency ordering. Apps install with system rights — only add
  administrator-reviewed packages.

### Drivers

- **Required packs:** disk drivers (AHCI/NVMe/RAID) — without them WinPE cannot see the disk;
  combined driver database; Wi-Fi drivers for laptops when booting over Wi-Fi. SEZOY downloads
  missing required packs automatically.
- **Recommended:** USB 3.0/3.1, touchpad, Wi-Fi packs for better compatibility.
- Download packs in **Settings → Drivers** (select-all + per-pack progress) before creating
  devices. During install, the client sends its hardware identity list; the server returns only
  the matching drivers, and remaining drivers install at first sign-in. This avoids loading
  gigabytes of drivers into RAM and speeds up WinPE boot.

---

## Diagnostics, monitoring & remote control

### Hardware diagnostics (TekDT HWDiag)

The **TekDT HWDiag** Live Linux toolkit boots from a Linux ISO with no OS installed and tests:
keyboard, speakers, microphone, CPU, disk SMART + read/write, RAM (memtest86+), display colors
and brightness, and Ethernet/Wi-Fi. It supports **Live Injection**: extra tool bundles in
Ventoy/iVentoy archive format, with a `sysroot` folder at the archive root. Enable the
diagnostic ISO in **Step 2 → ISO List** and diagnose before installing.

### Monitoring dashboard

- From another machine: `https://<server-ip>:5893/monitor`
- On the server: `https://127.0.0.1:5893/dashboard/monitor`
- Over SEZOY Wi-Fi: `https://192.168.137.1:5893/monitor`

Each client shows a live screen image, MAC/IP, current status (connected, preparing,
installing, …), and stage completion percentages.

### Remote control, commands & logs

- **In WinPE:** full-screen browser control, nothing extra to install.
- **Inside Windows:** a small client service waits for commands; **each connection shows a
  consent prompt to the client user** ("Allow this remote connection?"). Declining cancels
  immediately. Persistence is **once** (removed after restart) or **ask again at every boot**.
  There are no covert connections.
- **Commands:** shut down/restart, Continue (resume paused WinPE), custom command line, and
  **Get File** (fetch a text/log file from the client; up to 2000 lines, default last 500).
- **Logs:** **Status Logs** (state history, time, progress, messages) and **Error Logs**
  (detailed failure records). Check the error log before retrying.

---

## Operations & maintenance

<details>
<summary><strong>Watch E06 — Monitoring, Logs, Reports, Backup, API keys & Update (3:32)</strong></summary>

[![E06 operations preview](videos/previews/E06_operations-monitor-logs-reports.gif)](videos/E06_operations-monitor-logs-reports_en.mp4)

- **English:** [E06_operations-monitor-logs-reports_en.mp4](videos/E06_operations-monitor-logs-reports_en.mp4) · [subtitles](videos/subtitles/E06_operations-monitor-logs-reports_en.srt)
- **Tiếng Việt:** [E06_operations-monitor-logs-reports_vi.mp4](videos/E06_operations-monitor-logs-reports_vi.mp4) · [phụ đề](videos/subtitles/E06_operations-monitor-logs-reports_vi.srt)

</details>

- **Backup & restore:** schedule automatic backups daily, weekly (recommended), or monthly;
  cap how many backups are kept; create manual backups. The database key is encrypted at
  `ConfigData/database_key.enc`. If the password file is not inside a backup, supply it
  manually during restore. Keep one backup copy off the server.
- **Reports & scale:** the dashboard shows total machines deployed, running tasks, system
  status, and each run's time/status/result. With boot media, ISOs, complete driver packs, and
  accurate presets ready, SEZOY can install many machines simultaneously; follow each machine
  and intervene on errors. Simultaneous client count depends on license tier.
- **API access keys:** create in **Dashboard → Settings → API Keys**; each key has its own
  allowed API areas and expiry; revoked keys never work again. Treat keys like passwords and
  revoke immediately if exposed. Uploaded XML is validated before parsing to reject hostile
  declarations.
- **Audit logs** record dashboard activity for later review.

---

## Internet mode

Internet mode delivers install and boot data over the Internet under your SEZOY account. The
target machine does **not** need to be on the same LAN as a SEZOY server, and only ports **443
(HTTPS)** and **80 (HTTP)** are used — friendly to routers, modems, and firewalls.

Two ways to carry the device:

- **Write directly to the target machine's internal disk** — best when you are on site; from the
  next boot the machine enters SEZOY without a USB stick.
- **A prepared USB stick** — handy for field visits. Each stick carries its own access code and
  works only on the one machine registered to it.

The trade-off: the target must stay online for the whole Windows install or Linux boot. If the
connection drops, reconnect and run again from the start with the same device.

<details>
<summary><strong>Watch E07 — Internet mode & technician account (3:04)</strong></summary>

[![E07 internet mode preview](videos/previews/E07_internet-mode-tekdt-saas.gif)](videos/E07_internet-mode-tekdt-saas_en.mp4)

- **English:** [E07_internet-mode-tekdt-saas_en.mp4](videos/E07_internet-mode-tekdt-saas_en.mp4) · [subtitles](videos/subtitles/E07_internet-mode-tekdt-saas_en.srt)
- **Tiếng Việt:** [E07_internet-mode-tekdt-saas_vi.mp4](videos/E07_internet-mode-tekdt-saas_vi.mp4) · [phụ đề](videos/subtitles/E07_internet-mode-tekdt-saas_vi.srt)

</details>

### Technician account & Technician Area

1. Open <https://tekdt.org/saas> → **Technician Area**.
2. Register with your **provider code**, account name, password, email, and phone number — or
   sign in with an existing account.
3. Inside, issue an access code per customer machine with a memorable label. **The boot code is
   shown exactly once** — save it immediately; it cannot be viewed again after leaving the page.
4. Check your quota at the top (issued machines / allowed limit); ask your provider to raise it
   if needed. Revoke machines no longer in use to free quota.

### What you need

- A computer running **SEZOY Creator**: Windows 10+ or Linux; administrator rights when writing
  to a real disk.
- A technician SEZOY account.
- A target device: blank USB stick, external disk, or the internal disk of the target machine.
- Internet at the install site.

### Create a device with SEZOY Creator

**SEZOY Creator** is the open-source (MIT) tool for making Internet-mode boot devices:
<https://github.com/tekdt/sezoy-creator>. Its web interface runs only on the local machine (not
exposed to the network).

Supported output: UEFI with Secure Boot and Legacy BIOS, GPT or MBR, FAT32/exFAT/NTFS/ext4,
target architecture x86_64 or ARM64, created from Windows or Linux.

The four steps in Creator:

1. **Sign in** with your SEZOY account (enable 30-day remember only on your own technician
   machine).
2. **Step 1 — Pick a disk:** USB stick, external disk, or target internal disk. A disk holding
   the running OS is never reformatted; Creator only adds extra files.
3. **Step 2 — Configure:** partition table, data partition format, target architecture, disk
   label; Creator downloads any missing boot files.
4. **Step 3 — Confirm:** tick both confirmation boxes; changing the disk or any option clears
   them.
5. **Step 4 — Create:** by default Creator issues a new access code; to reuse a device for an old
   machine, pick its old code (marked "already registered"). Wait for completion.

> **Warning:** writing a whole disk erases everything on it. Double-check the selected disk.

<details>
<summary><strong>Watch E08 — sezoy-creator (2:38)</strong></summary>

[![E08 sezoy-creator preview](videos/previews/E08_sezoy-creator-usb.gif)](videos/E08_sezoy-creator-usb_en.mp4)

- **English:** [E08_sezoy-creator-usb_en.mp4](videos/E08_sezoy-creator-usb_en.mp4) · [subtitles](videos/subtitles/E08_sezoy-creator-usb_en.srt)
- **Tiếng Việt:** [E08_sezoy-creator-usb_vi.mp4](videos/E08_sezoy-creator-usb_vi.mp4) · [phụ đề](videos/subtitles/E08_sezoy-creator-usb_vi.srt)

</details>

### Boot the target machine

**Installing Windows**

1. Plug in the USB stick (skip if you wrote to the internal disk).
2. Power on and open the boot-device menu (often F12, F11, or Esc); choose the USB entry, or the
   SEZOY entry on the internal disk.
3. On SEZOY's install screen, connect Ethernet or Wi-Fi and let the machine connect.
4. Run the Windows install and keep power + network steady.
5. When finished, remove the USB stick and restart — the machine boots the new Windows from its
   internal disk.

**Booting Linux**

Plug in the stick or pick the Linux entry on the internal disk, connect the network on SEZOY's
screen, and enter SEZOY's Linux environment to inspect disk, memory, network, and more before
deciding to install Windows. Data is fetched over the Internet, so keep the connection up.

### What `sezoy-connector` does

`sezoy-connector` is a small component that runs temporarily on the target machine in both the
Windows install environment (WinPE / iSCSI) and the Linux environment (NBD). It lets the target
fetch data over the Internet and keeps the connection safe and steady. You install and
configure nothing; SEZOY picks the right build for the target architecture and downloads it when
needed. Without it, the target cannot fetch data over the Internet.

<details>
<summary><strong>Watch E09 — Internet boot flow & Client Connector (2:12)</strong></summary>

[![E09 internet boot connector preview](videos/previews/E09_internet-boot-connector.gif)](videos/E09_internet-boot-connector_en.mp4)

- **English:** [E09_internet-boot-connector_en.mp4](videos/E09_internet-boot-connector_en.mp4) · [subtitles](videos/subtitles/E09_internet-boot-connector_en.srt)
- **Tiếng Việt:** [E09_internet-boot-connector_vi.mp4](videos/E09_internet-boot-connector_vi.mp4) · [phụ đề](videos/subtitles/E09_internet-boot-connector_vi.srt)

</details>

### One access code per machine

Every USB stick or disk carries its own access code that opens only on the **one machine
registered to it**. Carrying a stick to another machine will not boot. Reinstalling Windows
erases old boot partitions; a lost or broken stick is gone too. To reuse the device for the
**same** old machine, write it again with that machine's old code in Creator Step 4. For a
different machine, create a new device with a new code.

### Internet-mode quick fixes

| Symptom | Fix |
|---|---|
| USB stick not in boot menu | Try another port; confirm creation finished; with Secure Boot on, pick the UEFI entry |
| Stick will not boot another machine | Expected — each device is registered to one machine; create/rewrite with that machine's own code |
| Connection drops during install/boot | Reconnect and run again from the start with the same device; no need to remake it |
| Stick broken or lost | Make a new stick and pick the machine's old access code at Step 4 |
| Out of device creations | Check the remaining quota in Creator's account menu; ask your provider to raise it |
| Forgotten account password | Use the forgot-password path for your SEZOY account, or ask your provider |

---

## License & updates

SEZOY licenses per server machine in three tiers:

- **FREE** — built-in trial, open the app and it runs, no key request. Limits: at most **8000
  hours** of runtime and at most **2 client machines booting simultaneously** (a third is
  blocked with a trial notice). The **first 30 days** run like ENTERPRISE; after that the limits
  apply. FREE is a trial, not a permanent free tier for production/fleets.
- **PRO** and **ENTERPRISE** — issued by TekDT against a machine's identity code. ENTERPRISE
  unlocks every advanced Settings area (password, API keys, Wi-Fi hotspot, internal DHCP,
  automatic backup). Language, Drivers, Update, and About work on every tier.

- **Machine fingerprint:** **Settings → About → Machine Fingerprint**; send it to TekDT for a
  license/upgrade. Swapping the motherboard or another core component can change the code — ask
  TekDT to reissue the license.
- **First activation** needs a network connection; later runs work offline.
- **Update:** **Settings → Update** checks automatically when opened online, or press **Check
  for updates**. There are **Beta** and **Stable** channels, an `.MSI` package on Windows or
  `.DEB` on Debian-family Linux, download progress with speed/size, automatic install after
  download, storage location, cleanup, and integrity verification before applying.
- **Support:** when online, the support widget in Settings carries your machine identity code,
  version, and license tier into messages; offline it hides.

---

## Security, system changes & limits

SEZOY turns a server machine into a network deployment server. Every change follows from three
jobs: clients network-boot, read ISO content from the server's network disk, and the dashboard
runs over HTTPS.

| Component | What SEZOY changes | Why | Undo |
|---|---|---|---|
| **HTTPS certificate** | Installs this machine's own self-signed certificate into the Windows trust store | Browsers and app downloaders trust `https://…:5893` | Remove manually from the trusted root store (`CN=TekDT Server`) |
| **Wi-Fi packet filter** | Optional **WinDivert** component, installed with consent; watches only boot-related address requests | Clients must boot over Wi-Fi while Windows shares the connection | Filter released when server stops; removable in the Remove tab |
| **Firewall** | Adds rules carrying SEZOY's name for its own program | Dashboard, downloader, remote screens accept inbound connections | Only rules with SEZOY's exact name are touched |
| **Network disk** | Clients read the original ISO in pieces over the network; no shared folders | On-demand reads without copying ISOs | Connections end when Boot Server stops |

- **Two separate keys:** the HTTPS connection key `Keys\tls_private_key.pem` is unique per
  machine; the license key `Keys\private_key.pem` is separate and never used for TLS. Using the
  shared trial key as the HTTPS key is refused.
- **Certificate scope:** the certificate is a leaf for this server only (`CA:FALSE`); it cannot
  issue certificates for other domain names. Anyone holding the key file can impersonate the
  server's addresses — guard it like a password.
- **Vault backup:** the HTTPS key is backed up in SEZOY's encrypted vault; after confirming the
  backup you may delete the disk copy and SEZOY restores it when needed. Overwriting the key
  file outside SEZOY is detected and restored from the vault.
- **Linux:** no Windows trust store or WinDivert; material lives in `/opt/sezoy/Keys/`; the
  installer opens required `ufw` ports when present; `45585/UDP` is never opened automatically.
- **On the newly installed client:** the server certificate is trusted (for app downloads),
  one-time self-removing tasks install selected apps, and a service waits for remote-control
  commands — only on machines you deployed. Inside Windows, remote control always requires the
  client user's consent.
- **What SEZOY never does:** no extra server autostart service; no modification of original ISOs
  during normal deployment; no hidden traffic decryption or impersonation by the packet filter;
  no issuance of certificates for other domains.
- **Known limits:** removing SEZOY does not automatically clean the trust-store certificate or
  firewall rules; WinDivert files are not removed automatically yet; browsers with their own
  trust store may still warn about the certificate; vault backups are not automatic — schedule
  backups; the trial license key is shared across trial installs (the HTTPS key is not).
- **Five-minute self-check:** inspect `CN=TekDT Server` in the trusted root store and verify
  `CA:FALSE`; list firewall rules carrying SEZOY's name; confirm ports `3260` and `10809` listen
  while Boot Server runs; check WinDivert only when Wi-Fi boot runs; use **Prepare environment**
  in **Settings → About** for step-by-step status.

---

## Troubleshooting at a glance

| Symptom | Check in order |
|---|---|
| **No boot menu** | Right boot source (network entry, unplug leftover USB); Boot Server running + correct NIC; pin boot method back to `auto` after three failures; swap port or test another machine |
| **Client loads WinPE but never connects** | Boot Server reachable from another machine; firewall ports open (Linux `45585` manual); client and server on same subnet; restart client after server IP change |
| **Install disk not visible** | Disk driver pack downloaded in Settings → Drivers; disk visible in firmware with matching RAID/AHCI mode; VM disk/controller attached; test another disk if hardware suspect |
| **Secure Boot blocks unsigned Linux ISO** | Enroll the kernel fingerprint once via MOK; signed ISOs boot directly; after firmware update, clear the server-side MOK hint and re-enroll |
| **Windows 11 refuses TPM/RAM/CPU (Microsoft Setup)** | Enable the hardware-requirement bypass group in the preset; SEZOY route skips these checks — recheck its preset |
| **Stuck on first-run setup screens** | Fix preset validation errors; enable network/online-account bypass; hide OEM/Wi-Fi screens; check local account naming rules |
| **Selected apps missing** | Target has network at first sign-in; app is part of the machine's preset (Step 3 ticks only affect default presets); baked patches applied; custom package checksum matches |
| **Remote control black or instantly cancelled** | Reopen the full-screen window for WinPE; inside Windows the client user must accept the consent prompt; after reboot in `once` mode start a new session; confirm machine is online |
| **Browser warns about certificate** | Complete one server restart cycle after first install; allow trust-store install at first launch; server address changed (self-created cert recreates; own key does not); another browser may use its own store |
| **Machine errors midway** | Read that machine's Error Log first; fetch the detailed log file tail via Get File; fix one cause, retry one test machine; repeated hardware errors → run HWDiag |

More symptoms and step-by-step fixes: <https://tekdt.org/docs> → **Common problems**.

---

## What is in this repository

| Path | Contents |
|---|---|
| [`README.md`](README.md), [`README.vi.md`](README.vi.md) | This guide (English / Tiếng Việt) |
| [`videos/`](videos/README.md) | 20 guide videos (10 episodes × EN/VI), previews, 44 subtitle files, metadata |
| [`logo-256.png`](logo-256.png) | SEZOY logo |
| [`linux_distros.json`](linux_distros.json) | Linux distribution catalog used by the dashboard |
| [`update_linux_distros.py`](update_linux_distros.py), [`.github/workflows/update-distros.yml`](.github/workflows/update-distros.yml) | Automatic catalog updater |
| [`LICENSES/`](LICENSES/) | SEZOY EULA, Privacy Policy, third-party notices |
| [**Releases**](https://github.com/tekdt/sezoybin/releases) | `SEZOY_beta.msi` (Beta channel) and `SEZOY.msi` (Stable channel when published) |

### Video credits

Background music in the guide videos is licensed under **Creative Commons Attribution 4.0
International (CC BY 4.0)** — <https://creativecommons.org/licenses/by/4.0/>:

- **"Deliberate Thought"** — Kevin MacLeod (incompetech.com)
- **"Wallpaper"** — Kevin MacLeod (incompetech.com)
- **"Inspired"** — Kevin MacLeod (incompetech.com)

Licensed under Creative Commons: By Attribution 4.0 License. Videos use real SEZOY UI captures
and screenshots; no AI-recreated product interface.

---

## Links

- **Documentation:** <https://tekdt.org/docs>
- **YouTube channel:** <https://www.youtube.com/@TekDT-org>
- **SEZOY Creator (open source, MIT):** <https://github.com/tekdt/sezoy-creator>
- **Technician Area (Internet mode):** <https://tekdt.org/saas>
- **Releases:** <https://github.com/tekdt/sezoybin/releases>
- **Source code:** SEZOY core is not public; `sezoy-creator` is open source under MIT.
