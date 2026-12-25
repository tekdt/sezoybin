<p align="center">
  <img src="logo-256.png" alt="SEZOY" width="128">
</p>

<h1 align="center">SEZOY</h1>

<p align="center"><strong>Nền tảng triển khai Windows — một bảng điều khiển web cho cài đặt bằng USB, LAN/WLAN và Internet.</strong></p>

<p align="center"><a href="README.md">English</a> | <strong>Tiếng Việt</strong></p>

<p align="center"><a href="https://tekdt.org/docs">Tài liệu</a> · <a href="#video-hướng-dẫn">Video hướng dẫn</a> · <a href="https://github.com/tekdt/sezoybin/releases">Bản phát hành</a> · <a href="#bắt-đầu-nhanh">Bắt đầu nhanh</a></p>

---

## SEZOY là gì

**SEZOY** là phần mềm triển khai Windows của **TekDT**. Phần mềm chạy trên một máy tính đóng vai
trò máy chủ và được điều khiển hoàn toàn từ trình duyệt web. Dùng SEZOY khi bạn cài nhiều máy
giống nhau, hoặc cài lại một máy tại chỗ mà không phải lặp lại các bước cài Windows thủ công.

SEZOY đảm nhận ba việc:

1. **Đưa máy đích vào môi trường cài đặt** — bằng USB, qua mạng LAN/Wi-Fi của bạn, hoặc qua
   Internet.
2. **Tự động áp dụng cấu hình cài đặt đã chuẩn bị** — thay vì phải bấm qua từng màn hình cài
   Windows trên máy đích.
3. **Cho phép theo dõi và kiểm tra máy đích từ xa** trong lúc cài đặt.

Không cần máy chủ chuyên dụng cố định: mọi máy Windows 10/11 64-bit đều có thể làm máy chủ, và
bản beta dành cho máy chủ Linux họ Debian cũng đã có. Máy đích không cần cài sẵn bất cứ thứ gì.

> **Tài liệu đầy đủ:** <https://tekdt.org/docs> — cài đặt, từng màn hình dashboard, Unattend/Profiles,
> driver, Internet mode, ghi chú bảo mật và xử lý sự cố.

### Bốn điều SEZOY không phải

- **Không phải bộ công cụ cứu hộ.** SEZOY chuẩn bị môi trường cài Windows; phần mềm không kèm
  công cụ sửa chữa hệ thống.
- **Không chỉ là giao diện bọc ngoài các màn hình cài Windows.** Một số bước được tổ chức theo
  cách riêng của SEZOY nên quy trình có thể khác cách cài tay — đó là thiết kế, không phải lỗi.
- **Không phải nền tảng triển khai quy mô doanh nghiệp cực lớn.** SEZOY phục vụ đội kỹ thuật,
  cửa hàng sửa chữa và công việc hiện trường; phần mềm không thay thế hệ thống triển khai quy mô
  hạ tầng lớn.
- **Đừng suy diễn theo thói quen cài tay.** Hãy làm theo mô tả của từng bước trong tài liệu;
  phần lớn khác biệt so với cài thủ công đều được giải thích ngay tại chỗ.

### Ba cách đưa dữ liệu cài đặt tới máy

| Cách | Máy đích ở đâu | Cách boot |
|---|---|---|
| **USB drive** | Bất kỳ đâu — không cần mạng | Boot từ USB do SEZOY tạo |
| **Mạng của bạn (LAN / WLAN)** | Cùng mạng nội bộ hoặc cùng điểm truy cập Wi-Fi | PXE / HTTP Boot từ Boot Server của SEZOY |
| **Internet mode** | Bất kỳ đâu có Internet, không cần cùng LAN | USB đã chuẩn bị hoặc ghi trực tiếp vào ổ trong; dữ liệu đi qua HTTPS 443 / HTTP 80 theo tài khoản SEZOY của bạn |

<details>
<summary><strong>Xem trailer (E00, 56 giây)</strong> — bấm ảnh xem trước để phát trên GitHub</summary>

[![Xem trước trailer E00](videos/previews/E00_trailer.gif)](videos/E00_trailer_en.mp4)

- **English:** [E00_trailer_en.mp4](videos/E00_trailer_en.mp4) · [phụ đề](videos/subtitles/E00_trailer_en.srt)
- **Tiếng Việt:** [E00_trailer_vi.mp4](videos/E00_trailer_vi.mp4) · [phụ đề](videos/subtitles/E00_trailer_vi.srt)

</details>

---

## Video hướng dẫn

Chuỗi video giới thiệu gồm 10 tập (E00–E09), đi từ cài đặt lần đầu tới Internet mode. Mỗi tập
có **bản tiếng Anh** (chính) và **bản tiếng Việt** trên cùng timeline hình. Video được lưu trong
kho này tại [`videos/`](videos/README.md); bấm ảnh xem trước để mở video đầy đủ, hoặc dùng link
trực tiếp. Phụ đề (`.srt` và `.vtt`) nằm trong [`videos/subtitles/`](videos/subtitles/).

| Tập | Chủ đề | Thời lượng | English | Tiếng Việt |
|---|---|---|---|---|
| **E00** | Trailer: một nền tảng, mọi cách cài đặt | 0:56 | [Xem](videos/E00_trailer_en.mp4) | [Xem](videos/E00_trailer_vi.mp4) |
| **E01** | SEZOY là gì? | 2:11 | [Watch](videos/E01_what-is-sezoy_en.mp4) | [Xem](videos/E01_what-is-sezoy_vi.mp4) |
| **E02** | Cài đặt & chạy lần đầu | 3:15 | [Watch](videos/E02_install-first-run_en.mp4) | [Xem](videos/E02_install-first-run_vi.mp4) |
| **E03** | Settings: mạng, DHCP, Wi-Fi | 3:31 | [Watch](videos/E03_settings-network-dhcp_en.mp4) | [Xem](videos/E03_settings-network-dhcp_vi.mp4) |
| **E04** | Workflow 3 bước: USB & Network Boot | 2:45 | [Watch](videos/E04_workflow-usb-network-boot_en.mp4) | [Xem](videos/E04_workflow-usb-network-boot_vi.mp4) |
| **E05** | Profiles, Unattend Generator & Catalog | 4:09 | [Watch](videos/E05_profiles-unattend-catalog_en.mp4) | [Xem](videos/E05_profiles-unattend-catalog_vi.mp4) |
| **E06** | Vận hành: Monitor, Logs, Reports & Backup | 3:32 | [Watch](videos/E06_operations-monitor-logs-reports_en.mp4) | [Xem](videos/E06_operations-monitor-logs-reports_vi.mp4) |
| **E07** | Internet mode & tài khoản kỹ thuật `tekdt.org` | 3:04 | [Watch](videos/E07_internet-mode-tekdt-saas_en.mp4) | [Xem](videos/E07_internet-mode-tekdt-saas_vi.mp4) |
| **E08** | `sezoy-creator`: tạo thiết bị boot | 2:38 | [Watch](videos/E08_sezoy-creator-usb_en.mp4) | [Xem](videos/E08_sezoy-creator-usb_vi.mp4) |
| **E09** | Luồng boot Internet & Client Connector | 2:12 | [Watch](videos/E09_internet-boot-connector_en.mp4) | [Xem](videos/E09_internet-boot-connector_vi.mp4) |

> Video độ phân giải 1920×1080, 30 fps (H.264 + AAC). Nhạc nền CC BY 4.0 của Kevin MacLeod —
> xem [Ghi công video](#ghi-công-video). Bản ghép đầy đủ (28:13, EN/VI) được đăng trên kênh
> YouTube **TekDT**: <https://www.youtube.com/@TekDT-org>.

---

## Bắt đầu nhanh

### 1. Cài SEZOY lên máy chủ

Tải bản cài từ trang [**Releases**](https://github.com/tekdt/sezoybin/releases).

| Nền tảng | Gói | Ghi chú |
|---|---|---|
| **Windows 10/11 x64** | `.msi` / `.exe` (bản đầy đủ) | Cài per-user, sau đó **chạy SEZOY bằng quyền Administrator** — cổng DHCP 67 và TFTP 69 cần quyền cao |
| **Trình quản lý gói Windows** | WinGet, Chocolatey | Mã gói hiện hành xem trong tài liệu |
| **Linux (beta, họ Debian)** | `SEZOY-beta.deb` | `sudo apt install ./SEZOY-beta.deb`, sau đó `sudo systemctl enable --now sezoy`; phải chạy bằng root |

- **Lần mở đầu tiên cần Internet** để kích hoạt một lần và tải công cụ; sau đó SEZOY chạy hoàn
  toàn offline.
- Giấy phép **FREE** tích hợp sẵn — mở app là chạy, không cần xin key.
- Mở dashboard tại **<https://localhost:5893/dashboard/>** (trên máy chủ) hoặc
  `https://<server-ip>:5893/dashboard/` từ máy khác trong mạng.
- Trên Windows, lần chạy đầu hỏi ngay trên màn hình máy chủ cách tạo chứng chỉ HTTPS (dùng key
  riêng hay SEZOY tự tạo) và có cài vào trust store Windows không.
- Trên Linux, chạy bằng root (`sudo sezoy --no-delay` hoặc unit `sezoy`). Lần chạy đầu trong
  terminal hỏi cùng câu hỏi TLS. Với service không có terminal, đặt key sẵn trong `/opt/sezoy/Keys/`
  hoặc đặt `SEZOY_TLS_AUTO=1`.

<details>
<summary><strong>Xem E02 — Cài đặt & chạy lần đầu (3:15)</strong></summary>

[![Xem trước E02 cài đặt và chạy lần đầu](videos/previews/E02_install-first-run.gif)](videos/E02_install-first-run_en.mp4)

- **English:** [E02_install-first-run_en.mp4](videos/E02_install-first-run_en.mp4) · [subtitles](videos/subtitles/E02_install-first-run_en.srt)
- **Tiếng Việt:** [E02_install-first-run_vi.mp4](videos/E02_install-first-run_vi.mp4) · [phụ đề](videos/subtitles/E02_install-first-run_vi.srt)

</details>

### 2. Chọn cách triển khai

| Cách | Dùng khi |
|---|---|
| **USB Drive** | Bạn muốn một USB/ổ boot cài Windows trực tiếp, từng máy một |
| **Boot Server** | Bạn muốn máy khách trên LAN hoặc Wi-Fi boot mạng vào môi trường cài đặt |
| **Internet mode** | Máy đích ở xa, không có máy chủ SEZOY tại chỗ; dùng USB đã chuẩn bị hoặc ghi trực tiếp vào ổ trong của máy |

Xem [Workflow 3 bước](#workflow-3-bước), [Triển khai qua LAN & Wi-Fi](#triển-khai-qua-lan--wi-fi) và
[Internet mode](#internet-mode).

### 3. Cổng máy chủ sử dụng

| Cổng | Giao thức | Mục đích |
|---|---|---|
| **67** | UDP | DHCP / ProxyDHCP |
| **69** | UDP | TFTP cho PXE boot |
| **5893** | TCP (HTTPS) | Dashboard, API, tài liệu API, tải gói cập nhật |
| **6824** | TCP (HTTP) | File boot mạng, file trong ISO, stream ISO |
| **3260** | TCP | Network disk cho máy khách cài Windows |
| **10809** | TCP | Network disk cho máy khách boot Linux |
| **45585** | UDP | Máy khách tìm lại máy chủ khi địa chỉ máy chủ đổi (SEZOY không tự mở cổng này; trên Linux mở tay khi cần) |

Dashboard luôn nghe cổng `5893`; dịch vụ boot chỉ nghe trên card mạng chọn ở Bước 1. Chi tiết và
ghi chú firewall xem trong [tài liệu](https://tekdt.org/docs).

---

## Workflow 3 bước

Dashboard web là một Single Page Application tại `https://localhost:5893/dashboard/`, thay thế
ứng dụng desktop cũ và tổ chức việc triển khai thành ba bước.

<details>
<summary><strong>Xem E04 — Workflow 3 bước, USB & Network Boot (2:45)</strong></summary>

[![Xem trước E04 workflow](videos/previews/E04_workflow-usb-network-boot.gif)](videos/E04_workflow-usb-network-boot_en.mp4)

- **English:** [E04_workflow-usb-network-boot_en.mp4](videos/E04_workflow-usb-network-boot_en.mp4) · [subtitles](videos/subtitles/E04_workflow-usb-network-boot_en.srt)
- **Tiếng Việt:** [E04_workflow-usb-network-boot_vi.mp4](videos/E04_workflow-usb-network-boot_vi.mp4) · [phụ đề](videos/subtitles/E04_workflow-usb-network-boot_vi.srt)

</details>

### Bước 1 — Boot Device (USB) hoặc Boot Server (Mạng)

Chỉ một chế độ hoạt động tại một thời điểm.

**Chế độ USB Drive**

- Chọn USB đang cắm (tuỳ chọn hiện mọi ổ kể cả ổ trong — cẩn thận).
- Cấu trúc ổ: **GPT (UEFI)** hoặc **MBR (Legacy BIOS)**; định dạng: exFAT, NTFS hoặc FAT32.
- Lấp đầy dung lượng trống, lược edition Windows không chọn, chọn theme boot, chỉ chép phần mềm
  đã chọn.
- Tự chọn ổ: No, FIRST, MAX, MIN, CLOSEST hoặc DISKID (chỉ áp dụng cho tuyến SEZOY).

**Chế độ Boot Server**

- Chọn card mạng hướng tới máy khách. Chỉ tick **Show virtual adapters** với VMware, Hyper-V
  hoặc NIC ảo khác.
- PXE (TFTP) và HTTP Boot (TCP 6824) khởi động cùng Boot Server.
- Chế độ DHCP nằm ở **Settings → DHCP**: ProxyDHCP (mặc định), Full DHCP hoặc External.
- **Wi-Fi AP Boot:** nếu máy không có card Ethernet nhưng card Wi-Fi hỗ trợ AP mode, SEZOY hiện
  mục Wi-Fi Access Point (Windows cần add-on WinDivert; Linux dùng `hostapd`/`iw`, beta).
- Khi Boot Server đang chạy, cấu hình bị khoá. Bấm **Stop Boot Server** để chỉnh.

### Bước 2 — Quản lý ISO (4 tab)

| Tab | Tác dụng |
|---|---|
| **ISO List** | Dùng ISO có sẵn trên máy: thêm/xoá, chọn edition Windows, bật/tắt `tekdt-hwdiag-live-linux.iso` |
| **Microsoft download (Selenium)** | Chọn edition → language → architecture để tải ISO Windows 10/11 chính chủ (không hỗ trợ Windows Server) |
| **Fido Script** (chỉ máy chủ Windows) | Tải nhiều phiên bản Windows qua `pbatard/Fido`; ẩn trên Linux; đừng tải dồn dập kẻo Microsoft chặn tạm |
| **Linux Distro** (cần Internet) | Duyệt distro → edition → version từ catalog Linux của SEZOY; ISO Linux luôn ở chế độ **Manual** |

**Deployment Modes khi chọn edition Windows**

| Chế độ | Chuyện gì xảy ra khi cài | Nên dùng khi |
|---|---|---|
| **SEZOY (Panther Drop-in)** — mặc định, được kiểm thử nhiều nhất | Module **SEZOY-OSD** trong WinPE tự phân vùng ổ, áp image bằng `DISM /Apply-Image` (`.wim` / `.esd`), nạp driver khớp, áp `offline-package.xml`, ghi `panther-unattend.xml` vào `C:\Windows\Panther\` và hỗ trợ Auto Disk Selection | Cài hàng loạt, không chạm tay, đã cấu hình trong Unattend Generator |
| **Microsoft Setup (Standard Setup)** | Giao cho `setup.exe` gốc của ISO, kèm phân vùng nâng cao, unattend XML đầy đủ, Data Image và bỏ kiểm tra phần cứng Windows 11 | Khi bạn thực sự cần quy trình setup gốc của Microsoft hoặc muốn kiểm soát thủ công; ít được kiểm thử hơn trên các bản Windows mới |

> **USB = mỗi ISO một chế độ (nút radio).** **Boot Server = được tick nhiều chế độ**; Deployment
> Profile của từng máy khách quyết định chế độ nào khi boot.

Gắn đúng một preset cho mỗi ISO Windows ở cột install-mode. ISO không có preset sẽ dừng lại chờ
bấm tay khi boot.

### Bước 3 — Ứng dụng sau cài (WinGet catalog)

Duyệt catalog WinGet ngay trên dashboard (tìm kiếm, lọc danh mục, rescan, thẻ ứng dụng), tick
gói ở **Browse Catalog**, xem lại ở **Selected Packages**, rồi bấm **Create** (hoặc **Start
creating**). Ứng dụng tick ở đây chỉ áp dụng cho hai preset mặc định (*Default SEZOY* và
*Default Standard Setup*); preset tuỳ chỉnh giữ danh sách riêng.

### Đường zero-touch

1. Mở **Unattend Generator**, cấu hình và bấm **Save Preset**.
2. Mở **Deployment Profiles**, tạo profile trỏ tới preset đó, kèm điều kiện phần cứng và thứ tự
   ưu tiên.
3. Gắn preset cho ISO ở Bước 2 rồi bấm **Create**.

Máy khách khi boot sẽ lấy profile khớp đầu tiên và cài đặt không cần bấm gì.

---

## SEZOY làm được gì

| Tính năng | Giá trị mang lại |
|---|---|
| **Triển khai USB** | USB/ổ boot với GPT/MBR, exFAT/NTFS/FAT32, theme boot, lược edition, tự chọn ổ |
| **Network boot** | Boot Server PXE + HTTP qua LAN, Wi-Fi AP Boot, ProxyDHCP/Full DHCP/External DHCP, ghim phương thức boot theo máy |
| **Quản lý ISO** | ISO có sẵn, tải Microsoft bằng Selenium, script Fido, catalog Linux, xem/tải file trong ISO trên trình duyệt |
| **Cài Windows tự động** | Unattend hai file (`offline-package.xml` + `panther-unattend.xml`), preset, profile, Test Match, Auto Disk Selection |
| **Ứng dụng sau cài** | Catalog WinGet, patch Microsoft Update Catalog theo KB, gói nội bộ với kiểm tra checksum |
| **Driver** | Gói driver bắt buộc/khuyến nghị; máy khách gửi phần cứng và chỉ nhận driver khớp khi cài, driver còn thiếu cài lúc đăng nhập đầu |
| **Chẩn đoán** | Bộ TekDT HWDiag Live Linux (CPU, RAM, disk SMART + đọc/ghi, màn hình, bàn phím/âm thanh/mic, mạng) và Live Injection |
| **Theo dõi & điều khiển từ xa** | Tiến trình trực tiếp, xem/điều khiển màn hình, điều khiển toàn màn hình WinPE, máy khách đồng ý trong Windows, lệnh, lấy file, log trạng thái/lỗi |
| **Vận hành** | Báo cáo triển khai, audit log, sao lưu/phục hồi theo lịch, API key, kênh cập nhật |
| **Internet mode** | Cài Windows và boot Linux từ xa qua 443/80, tài khoản kỹ thuật, mã truy cập theo máy, `sezoy-creator` mã nguồn mở |
| **Máy chủ Windows hoặc Linux** | Bản Windows đầy đủ; bản beta `.deb` họ Debian hỗ trợ network boot và cài đặt |

<details>
<summary><strong>Xem E01 — SEZOY là gì? (2:11)</strong></summary>

[![Xem trước E01 SEZOY là gì](videos/previews/E01_what-is-sezoy.gif)](videos/E01_what-is-sezoy_en.mp4)

- **English:** [E01_what-is-sezoy_en.mp4](videos/E01_what-is-sezoy_en.mp4) · [subtitles](videos/subtitles/E01_what-is-sezoy_en.srt)
- **Tiếng Việt:** [E01_what-is-sezoy_vi.mp4](videos/E01_what-is-sezoy_vi.mp4) · [phụ đề](videos/subtitles/E01_what-is-sezoy_vi.srt)

</details>

---

## Triển khai qua LAN & Wi-Fi

### Chế độ DHCP (Settings → DHCP)

| Chế độ | Hành vi | Dùng khi |
|---|---|---|
| **ProxyDHCP** (mặc định) | Không cấp IP; chỉ trả lời yêu cầu boot PXE/HTTP và chỉ chỗ lấy file boot. Router vẫn cấp IP như bình thường. | LAN thông thường đã có router/DHCP server |
| **Full DHCP** | Cấp IP cho mọi máy khách trên card mạng đã chọn (pool mặc định `.100–.250`) và cung cấp router/DNS. Không tự phát hiện xung đột. | Chỉ dùng dây trực tiếp, switch cô lập hoặc lab riêng — **tuyệt đối không đặt cạnh DHCP server khác** |
| **External DHCP** | SEZOY không cấp IP. Bạn khai báo địa chỉ máy chủ boot và tên file boot trên router/DHCP server hiện có. | Mạng quản trị cần router giữ quyền cấp phát |

- Pool địa chỉ, địa chỉ router và name server cấu hình ở **Settings → DHCP**, không phải ở Bước 1.
  Dải không hợp lệ bị từ chối kèm thông báo rõ ràng.
- **Wi-Fi AP Boot luôn dùng Full DHCP** cho máy khách không dây (`192.168.137.x` trên Windows),
  kể cả khi mạng dây đang dùng ProxyDHCP. Hãy quy hoạch subnet đó riêng.

<details>
<summary><strong>Xem E03 — Settings, mạng & DHCP (3:31)</strong></summary>

[![Xem trước E03 settings mạng DHCP](videos/previews/E03_settings-network-dhcp.gif)](videos/E03_settings-network-dhcp_en.mp4)

- **English:** [E03_settings-network-dhcp_en.mp4](videos/E03_settings-network-dhcp_en.mp4) · [subtitles](videos/subtitles/E03_settings-network-dhcp_en.srt)
- **Tiếng Việt:** [E03_settings-network-dhcp_vi.mp4](videos/E03_settings-network-dhcp_vi.mp4) · [phụ đề](videos/subtitles/E03_settings-network-dhcp_vi.srt)

</details>

### Wi-Fi AP Boot (HTTP Boot qua Wi-Fi)

- Mặc định máy chủ phát SSID **`SEZOY_Boot`** với mật khẩu **`00000000`**. Hãy đổi cả hai trong
  **Settings → WiFi Network** trước khi dùng ở nơi công cộng/đông người.
- Máy khách nhận địa chỉ từ Full DHCP dành cho không dây của SEZOY rồi tải file boot qua Wi-Fi.
- Cần máy khách hỗ trợ **UEFI HTTP Boot** và card Wi-Fi trên máy chủ hỗ trợ AP mode. **Không hỗ
  trợ Legacy PXE qua Wi-Fi** — PXE cần card mạng có dây.
- **Settings → WiFi Network** có công tắc tổng (mặc định bật). Có thể phục vụ máy khách có dây và
  không dây cùng lúc; access point dùng subnet riêng còn mạng dây vẫn là đường chính.
- Windows cần add-on **WinDivert** (tuỳ chọn) cho Wi-Fi AP Boot; PXE/HTTP Boot có dây không bao
  giờ cần. Linux dùng `hostapd` + `iw` (thực nghiệm/beta; nên thử một máy trước).

### Phương thức boot, MOK, dung lượng & cổng

- **Phương thức boot UEFI:** `auto` (mặc định), `SNP-only` hoặc `Full iPXE`; Legacy BIOS luôn
  nhận file boot legacy. Có thể ghim phương thức theo MAC, và máy lỗi boot mạng ba lần liên tiếp
  sẽ tự chuyển sang `Full`.
- **ISO Linux không chữ ký khi bật Secure Boot:** SEZOY cho ghi nhận fingerprint kernel một lần
  qua màn hình MOK (`M` → enroll hash from disk → reboot). Nếu firmware bị cập nhật/reset, xoá dấu
  phía máy chủ ở **Dashboard → Clients → Clear MOK hints** rồi ghi nhận lại.
- **Dung lượng:** máy khách đọc ISO theo từng phần qua mạng. Với mỗi ISO Windows, SEZOY tách một
  file boot (thường vài trăm MB) vào `OutputDrivers`. Không di chuyển/xoá ISO khi máy khách đang boot.
- **Cổng dịch vụ:** `5893` HTTPS dashboard/API, `6824` HTTP boot/ISO, `3260` network disk Windows,
  `10809` network disk Linux, thêm `67/69` UDP nền và `45585` UDP tuỳ chọn. Windows thêm rule
  firewall cho chương trình của SEZOY; bản cài Linux mở cổng khi có `ufw` (mở `45585` bằng tay khi cần).
- **Xem nội dung ISO:** mở `https://localhost:5893/isos` (hoặc `https://<server-ip>:5893/isos`) để
  duyệt thư mục, tìm file, tải từng file hoặc copy link trực tiếp. Link file:
  `http://<server-ip>:6824/iso/<position>/<file-path>`. Toàn bộ ISO:
  `http://<server-ip>:6824/mount_iso/<position>/<name>`. Gói cập nhật:
  `https://<server-ip>:5893/api/packages/download/<file>`.

---

## Cài Windows tự động (Unattend Generator)

Cấu hình một lần trên máy chủ; mọi máy đích nhận cùng một quy trình cài đặt.

### Các file được sinh ra

| File | Giai đoạn | Nội dung |
|---|---|---|
| **`offline-package.xml`** | WinPE / `offlineServicing`, trước khi Windows boot lần đầu | Thiết lập hệ thống: quyền riêng tư, giới hạn thu thập dữ liệu, đăng ký OEM, tìm kiếm, đồng bộ |
| **`panther-unattend.xml`** | Setup Windows (specialize + oobeSystem) | Tài khoản, tự đăng nhập, bỏ màn hình setup, xoá bloatware, lệnh chạy lần đăng nhập đầu |
| **`applications_manifest.json`** | WinPE đọc | Danh sách ứng dụng cài sau; quyết định có cần bước cài app hay không |

### Preset

Preset gom toàn bộ câu trả lời setup Windows dưới một tên: ngôn ngữ, tài khoản, bố cục ổ, màn
hình bỏ qua, ứng dụng. **Default SEZOY** là tuyến chính; **Default Standard Setup** theo tuyến
Microsoft Setup. Tạo preset riêng cho từng nhóm máy; lưu/load/cập nhật/xoá; xuất XML để xem chính
xác máy sẽ nhận gì. Bảng kiểm tra sẽ báo lỗi như trùng tên tài khoản hoặc thiếu thông tin domain
— sửa trước khi chạy.

### Deployment Profiles

Profile = **điều kiện phần cứng + một preset + số ưu tiên**. Khi boot, máy khách gửi thông tin
phần cứng; máy chủ duyệt profile từ ưu tiên cao xuống thấp và áp dụng profile khớp đầu tiên. Máy
không khớp gì sẽ rơi xuống profile mặc định cuối danh sách. Điều kiện gồm hãng, model, CPU,
RAM/ổ theo khoảng, tiền tố MAC, PCI vendor/device và dải IP. **Test Match** cho phép mô phỏng máy
trước khi boot máy thật.

<details>
<summary><strong>Xem E05 — Profiles, Unattend Generator & Catalog (4:09)</strong></summary>

[![Xem trước E05 profiles unattend catalog](videos/previews/E05_profiles-unattend-catalog.gif)](videos/E05_profiles-unattend-catalog_en.mp4)

- **English:** [E05_profiles-unattend-catalog_en.mp4](videos/E05_profiles-unattend-catalog_en.mp4) · [subtitles](videos/subtitles/E05_profiles-unattend-catalog_en.srt)
- **Tiếng Việt:** [E05_profiles-unattend-catalog_vi.mp4](videos/E05_profiles-unattend-catalog_vi.mp4) · [phụ đề](videos/subtitles/E05_profiles-unattend-catalog_vi.srt)

</details>

### Auto Disk Selection (chỉ tuyến SEZOY)

| Quy tắc | Chọn |
|---|---|
| **No automatic choice** | Hiện màn hình chọn ổ thủ công |
| **FIRST** | Ổ có ID thấp nhất |
| **MAX / MIN** | Ổ lớn nhất / nhỏ nhất |
| **CLOSEST** | Ổ có dung lượng gần giá trị bạn nhập nhất |
| **DISKID** | Một ID ổ cụ thể |

> **Cảnh báo:** chế độ tự động phân vùng lại ổ đã chọn và ghi đè không hỏi lại. Kiểm tra kỹ trước
> khi bật; với máy làm một lần, nên chọn ổ thủ công.

### Màn hình setup, quyền riêng tư & bỏ qua mạng

- Ẩn màn hình đăng ký OEM, màn hình ép tài khoản online (kể cả Windows 11 24H2+) và màn hình
  Wi-Fi để dùng tài khoản cục bộ.
- Tuỳ chọn quyền riêng tư áp dụng trong WinPE: dữ liệu chẩn đoán cơ bản, tắt advertising ID,
  SmartScreen, gợi ý tìm kiếm, đồng bộ OneDrive, Cortana — có lớp dự phòng nếu lớp chính lỗi.
- **Bỏ qua mạng hai lớp** cho phép hoàn tất setup với tài khoản cục bộ và không cần Internet; tuỳ
  chọn **Prevent automatic BitLocker device encryption** tránh rắc rối recovery key trên VM/lab.
- **Tài khoản:** tên/mật khẩu tuỳ chọn hoặc bật built-in Administrator. Tài khoản được tạo tạm
  quyền administrator để cài app sau, rồi hạ xuống nhóm bạn chọn. Tối đa 20 ký tự, không kết thúc
  bằng dấu chấm, tránh tên hệ thống (`Administrator`, `Guest`, `System`, …); ký tự cấm:
  `/ \ [ ] : ; | = , + * ? < > "`.
- **Xoá ứng dụng cài sẵn:** chạy lúc đăng nhập đầu; Notepad, Calculator, Paint và Snipping Tool bị
  khoá trừ khi tick **Allow removing Essential apps**. Trên Windows 11 24H2+, việc xoá có thể lỗi
  hoặc Windows Update cài lại — nên thử một máy trước.
- **Bố cục ổ (tuyến Microsoft Setup):** các loại phân vùng ESP, MSR, Windows, Recovery, Data;
  preset nhanh UEFI/Legacy; Data Images (`secondary.wim`) cần phân vùng đích, đường dẫn image
  nguồn và image index; giữ Recovery ở cuối ổ.
- **Bỏ kiểm tra phần cứng Windows 11 (chỉ Microsoft Setup):** bỏ qua TPM 2.0, Secure Boot, RAM,
  dung lượng ổ, số nhân CPU, dung lượng ổ OS, kích thước màn hình, WinSAT, compatibility exchange.
  Tuyến SEZOY không đi qua các kiểm tra này.

### Các pha chạy script

| Pha | Chạy khi | Quyền | Phù hợp cho |
|---|---|---|---|
| **System** | Boot Windows đầu tiên, trước màn hình setup | System (cao nhất) | Driver, thiết lập hệ thống, file cấu hình dùng chung |
| **DefaultUser** | Cùng lần boot đầu | Template tài khoản mới | Cấu hình mà mọi tài khoản tạo sau đều kế thừa |
| **UserOnce** | Đúng một lần ở lần đăng nhập đầu của mỗi tài khoản | Tài khoản đó | Kích hoạt, tác vụ nền, dọn file |
| **FirstLogon** | Sau màn hình setup, khi người dùng đăng nhập | Người dùng vừa đăng nhập | Cấu hình theo người dùng và xác minh triển khai |

Chọn sai pha sẽ lỗi âm thầm — hãy khớp công việc với quyền cần thiết.

---

## Ứng dụng & driver

### Ứng dụng cài tự động sau Windows

- **WinGet** (cài ở lần đăng nhập đầu): ba phương thức — **AppX** (app WinGet đầy đủ, đầy đủ
  nhất), **PowerShellGet** (chậm hơn; chạy được trên Windows Server 2022, tự nhận diện) và
  **Portable** (tính năng rút gọn). Mọi gói đều được kiểm tra toàn vẹn. **Máy đích cần mạng ở
  bước này**; cài hoàn toàn offline sẽ bỏ qua bước app.
- **Microsoft Update Catalog:** tìm patch theo số KB, phân loại security/critical/regular/rollup,
  và nhúng vào bản cài offline để máy có patch ngay từ lần boot đầu.
- **Custom Catalog:** installer của riêng bạn với kiểm tra checksum bắt buộc, tham số cài đặt
  định trước, tag và thứ tự phụ thuộc. App cài bằng quyền system — chỉ thêm gói đã được quản trị
  viên duyệt.

### Driver

- **Gói bắt buộc:** driver ổ đĩa (AHCI/NVMe/RAID) — thiếu gói này WinPE không thấy ổ; cơ sở dữ
  liệu driver tổng hợp; driver Wi-Fi cho laptop khi boot qua Wi-Fi. SEZOY tự tải gói bắt buộc còn thiếu.
- **Khuyến nghị:** USB 3.0/3.1, touchpad, Wi-Fi để tương thích tốt hơn.
- Tải gói ở **Settings → Drivers** (chọn tất cả + tiến trình từng gói) trước khi tạo thiết bị.
  Khi cài, máy khách gửi danh sách định danh phần cứng; máy chủ chỉ trả driver khớp, driver còn
  thiếu cài lúc đăng nhập đầu. Cách này tránh nạp hàng GB driver vào RAM và giúp WinPE boot nhanh hơn.

---

## Chẩn đoán, theo dõi & điều khiển từ xa

### Chẩn đoán phần cứng (TekDT HWDiag)

Bộ **TekDT HWDiag** Live Linux boot từ ISO Linux không cần cài hệ điều hành, kiểm tra: bàn phím,
loa, micro, CPU, disk SMART + đọc/ghi, RAM (memtest86+), màu/độ sáng màn hình, Ethernet/Wi-Fi. Hỗ
trợ **Live Injection**: gói công cụ thêm ở định dạng archive Ventoy/iVentoy, với thư mục `sysroot`
ở gốc archive. Bật ISO chẩn đoán ở **Bước 2 → ISO List** và chẩn đoán trước khi cài.

### Dashboard theo dõi

- Từ máy khác: `https://<server-ip>:5893/monitor`
- Trên máy chủ: `https://127.0.0.1:5893/dashboard/monitor`
- Qua Wi-Fi của SEZOY: `https://192.168.137.1:5893/monitor`

Mỗi máy khách hiển thị ảnh màn hình trực tiếp, MAC/IP, trạng thái hiện tại (đã kết nối, đang
chuẩn bị, đang cài, …) và phần trăm hoàn thành từng giai đoạn.

### Điều khiển từ xa, lệnh & log

- **Trong WinPE:** điều khiển toàn màn hình ngay trên trình duyệt, không cần cài thêm gì.
- **Trong Windows:** một service nhỏ trên máy khách chờ lệnh từ máy chủ; **mỗi lần kết nối, người
  dùng máy khách thấy hộp thoại đồng ý** ("Allow this remote connection?"). Từ chối là huỷ ngay.
  Chế độ lưu: **once** (mất sau khi khởi động lại) hoặc **ask again at every boot**. Không có kết
  nối lén.
- **Lệnh:** tắt/khởi động lại, Continue (tiếp tục WinPE đang tạm dừng), lệnh dòng lệnh tuỳ ý và
  **Get File** (lấy file văn bản/log từ máy khách; tối đa 2000 dòng, mặc định 500 dòng cuối).
- **Log:** **Status Logs** (lịch sử trạng thái, thời gian, tiến trình, thông điệp) và **Error Logs**
  (bản ghi lỗi chi tiết). Hãy xem error log trước khi thử lại.

---

## Vận hành & bảo trì

<details>
<summary><strong>Xem E06 — Theo dõi, Logs, Reports, Backup, API key & Update (3:32)</strong></summary>

[![Xem trước E06 vận hành](videos/previews/E06_operations-monitor-logs-reports.gif)](videos/E06_operations-monitor-logs-reports_en.mp4)

- **English:** [E06_operations-monitor-logs-reports_en.mp4](videos/E06_operations-monitor-logs-reports_en.mp4) · [subtitles](videos/subtitles/E06_operations-monitor-logs-reports_en.srt)
- **Tiếng Việt:** [E06_operations-monitor-logs-reports_vi.mp4](videos/E06_operations-monitor-logs-reports_vi.mp4) · [phụ đề](videos/subtitles/E06_operations-monitor-logs-reports_vi.srt)

</details>

- **Sao lưu & phục hồi:** lên lịch tự động hằng ngày, hằng tuần (khuyến nghị) hoặc hằng tháng;
  giới hạn số bản giữ lại; tạo bản sao lưu thủ công. Khoá database được mã hoá tại
  `ConfigData/database_key.enc`. Nếu file mật khẩu không nằm trong bản sao lưu, bạn phải cung cấp
  thủ công khi phục hồi. Nên giữ một bản sao lưu ngoài máy chủ.
- **Báo cáo & mở rộng:** dashboard hiển thị tổng số máy đã triển khai, tác vụ đang chạy, trạng
  thái hệ thống và thời gian/trạng thái/kết quả từng lần chạy. Khi đã có thiết bị boot, ISO, gói
  driver đầy đủ và preset chính xác, SEZOY có thể cài nhiều máy cùng lúc; theo dõi từng máy và
  can thiệp khi có lỗi. Số máy khách đồng thời phụ thuộc hạng giấy phép.
- **API access keys:** tạo ở **Dashboard → Settings → API Keys**; mỗi key có vùng API được phép
  và hạn riêng; key đã thu hồi không bao giờ dùng lại được. Coi key như mật khẩu và thu hồi ngay
  nếu lộ. File XML tải lên được kiểm tra trước khi parse để chặn khai báo độc hại.
- **Audit logs** ghi lại hoạt động trên dashboard để xem lại sau.

---

## Internet mode

Internet mode đưa dữ liệu cài đặt và boot tới máy đích qua Internet theo tài khoản SEZOY của bạn.
Máy đích **không** cần ở cùng LAN với máy chủ SEZOY, và chỉ dùng cổng **443 (HTTPS)** và **80
(HTTP)** — thân thiện với router, modem và firewall.

Hai cách mang thiết bị:

- **Ghi trực tiếp vào ổ trong của máy đích** — tốt nhất khi bạn có mặt tại máy; từ lần boot sau
  máy tự vào SEZOY mà không cần USB.
- **USB đã chuẩn bị** — tiện cho công tác hiện trường. Mỗi USB mang mã truy cập riêng và chỉ
  chạy trên đúng một máy đã đăng ký với mã đó.

Đánh đổi: máy đích phải duy trì kết nối trong suốt quá trình cài Windows hoặc boot Linux. Nếu
mất kết nối, hãy nối lại và chạy lại từ đầu với cùng thiết bị.

<details>
<summary><strong>Xem E07 — Internet mode & tài khoản kỹ thuật (3:04)</strong></summary>

[![Xem trước E07 Internet mode](videos/previews/E07_internet-mode-tekdt-saas.gif)](videos/E07_internet-mode-tekdt-saas_en.mp4)

- **English:** [E07_internet-mode-tekdt-saas_en.mp4](videos/E07_internet-mode-tekdt-saas_en.mp4) · [subtitles](videos/subtitles/E07_internet-mode-tekdt-saas_en.srt)
- **Tiếng Việt:** [E07_internet-mode-tekdt-saas_vi.mp4](videos/E07_internet-mode-tekdt-saas_vi.mp4) · [phụ đề](videos/subtitles/E07_internet-mode-tekdt-saas_vi.srt)

</details>

### Tài khoản kỹ thuật & Technician Area

1. Mở <https://tekdt.org/saas> → **Technician Area**.
2. Đăng ký với **provider code**, tên tài khoản, mật khẩu, email và số điện thoại — hoặc đăng
   nhập tài khoản đã có.
3. Bên trong, cấp mã truy cập cho từng máy khách với nhãn dễ nhớ. **Mã boot chỉ hiện đúng một
   lần** — lưu ngay; rời trang là không xem lại được.
4. Xem quota ở đầu trang (đã cấp / giới hạn); nhờ nhà cung cấp tăng nếu cần. Thu hồi máy không
   còn dùng để giải phóng quota.

### Bạn cần chuẩn bị

- Máy tính chạy **SEZOY Creator**: Windows 10+ hoặc Linux; quyền administrator khi ghi vào ổ thật.
- Tài khoản kỹ thuật SEZOY.
- Thiết bị đích: USB trống, ổ ngoài hoặc ổ trong của máy đích.
- Internet tại nơi cài đặt.

### Tạo thiết bị bằng SEZOY Creator

**SEZOY Creator** là công cụ mã nguồn mở (MIT) để tạo thiết bị boot cho Internet mode:
<https://github.com/tekdt/sezoy-creator>. Giao diện web của Creator chỉ chạy trên máy cục bộ
(không mở ra mạng).

Hỗ trợ đầu ra: UEFI có Secure Boot và Legacy BIOS, GPT hoặc MBR, FAT32/exFAT/NTFS/ext4, kiến trúc
đích x86_64 hoặc ARM64, tạo từ Windows hay Linux.

Bốn bước trong Creator:

1. **Đăng nhập** bằng tài khoản SEZOY (chỉ bật nhớ đăng nhập 30 ngày trên máy kỹ thuật của bạn).
2. **Bước 1 — Chọn ổ:** USB, ổ ngoài hoặc ổ trong của máy đích. Ổ chứa hệ điều hành đang chạy
   không bị format lại; Creator chỉ thêm file.
3. **Bước 2 — Cấu hình:** bảng phân vùng, định dạng phân vùng dữ liệu, kiến trúc đích, nhãn ổ;
   Creator tải các file boot còn thiếu.
4. **Bước 3 — Xác nhận:** tick cả hai ô xác nhận; đổi ổ hoặc bất kỳ tuỳ chọn nào sẽ xoá tick.
5. **Bước 4 — Create:** mặc định Creator cấp mã truy cập mới; để dùng lại thiết bị cho máy cũ,
   chọn mã cũ của máy (đánh dấu "already registered"). Chờ hoàn tất.

> **Cảnh báo:** ghi toàn bộ ổ sẽ xoá sạch dữ liệu trên đó. Kiểm tra kỹ ổ đã chọn.

<details>
<summary><strong>Xem E08 — sezoy-creator (2:38)</strong></summary>

[![Xem trước E08 sezoy-creator](videos/previews/E08_sezoy-creator-usb.gif)](videos/E08_sezoy-creator-usb_en.mp4)

- **English:** [E08_sezoy-creator-usb_en.mp4](videos/E08_sezoy-creator-usb_en.mp4) · [subtitles](videos/subtitles/E08_sezoy-creator-usb_en.srt)
- **Tiếng Việt:** [E08_sezoy-creator-usb_vi.mp4](videos/E08_sezoy-creator-usb_vi.mp4) · [phụ đề](videos/subtitles/E08_sezoy-creator-usb_vi.srt)

</details>

### Boot máy đích

**Cài Windows**

1. Cắm USB (bỏ qua nếu đã ghi vào ổ trong).
2. Bật máy và mở menu chọn thiết bị boot (thường F12, F11 hoặc Esc); chọn mục USB, hoặc mục SEZOY
   trên ổ trong.
3. Ở màn hình cài của SEZOY, kết nối Ethernet hoặc Wi-Fi và để máy kết nối.
4. Chạy cài Windows, giữ nguồn và mạng ổn định.
5. Khi xong, rút USB và khởi động lại — máy boot Windows mới từ ổ trong.

**Boot Linux**

Cắm USB hoặc chọn mục Linux trên ổ trong, kết nối mạng ở màn hình SEZOY và vào môi trường Linux
của SEZOY để kiểm tra ổ đĩa, bộ nhớ, mạng, … trước khi quyết định cài Windows. Dữ liệu được tải
qua Internet nên giữ kết nối ổn định.

### `sezoy-connector` làm gì

`sezoy-connector` là thành phần nhỏ chạy tạm trên máy đích ở cả môi trường cài Windows (WinPE /
iSCSI) và môi trường Linux (NBD). Nó giúp máy đích tải dữ liệu qua Internet và giữ kết nối an
toàn, ổn định. Bạn không cần cài hay cấu hình gì; SEZOY tự chọn bản build đúng kiến trúc và tải
khi cần. Không có nó, máy đích không thể tải dữ liệu qua Internet.

<details>
<summary><strong>Xem E09 — Luồng boot Internet & Client Connector (2:12)</strong></summary>

[![Xem trước E09 internet boot connector](videos/previews/E09_internet-boot-connector.gif)](videos/E09_internet-boot-connector_en.mp4)

- **English:** [E09_internet-boot-connector_en.mp4](videos/E09_internet-boot-connector_en.mp4) · [subtitles](videos/subtitles/E09_internet-boot-connector_en.srt)
- **Tiếng Việt:** [E09_internet-boot-connector_vi.mp4](videos/E09_internet-boot-connector_vi.mp4) · [phụ đề](videos/subtitles/E09_internet-boot-connector_vi.srt)

</details>

### Mỗi mã truy cập thuộc một máy

Mỗi USB hoặc ổ đĩa mang mã truy cập riêng, chỉ mở trên **đúng một máy đã đăng ký với nó**. Cắm
sang máy khác sẽ không boot được. Cài lại Windows xoá phân vùng boot cũ; USB mất/hỏng cũng vậy.
Để dùng lại thiết bị cho **cùng** máy cũ, hãy ghi lại bằng mã cũ của máy đó ở Creator Bước 4. Với
máy khác, hãy tạo thiết bị mới với mã mới.

### Sự cố Internet mode nhanh

| Triệu chứng | Cách xử lý |
|---|---|
| USB không hiện trong menu boot | Thử cổng khác; xác nhận đã tạo xong; bật Secure Boot thì chọn mục UEFI |
| USB không boot được máy khác | Đúng thiết kế — mỗi thiết bị gắn một máy; tạo/ghi lại bằng mã của chính máy đó |
| Mất kết nối giữa chừng | Nối lại mạng và chạy lại từ đầu với cùng thiết bị; không cần làm lại thiết bị |
| USB hỏng hoặc mất | Làm USB mới và chọn mã cũ của máy ở Bước 4 |
| Hết lượt tạo thiết bị | Xem quota còn lại trong menu tài khoản Creator; nhờ nhà cung cấp tăng |
| Quên mật khẩu tài khoản | Dùng đường khôi phục mật khẩu của tài khoản SEZOY, hoặc hỏi nhà cung cấp |

---

## Giấy phép & cập nhật

SEZOY cấp phép theo từng máy chủ, gồm ba hạng:

- **FREE** — bản dùng thử tích hợp, mở app là chạy, không cần xin key. Giới hạn: tối đa **8000
  giờ** chạy và tối đa **2 máy khách boot đồng thời** (máy thứ ba bị chặn kèm thông báo dùng thử).
  **30 ngày đầu** chạy như ENTERPRISE; sau đó áp giới hạn trên. FREE là bản dùng thử, không phải
  hạng miễn phí vĩnh viễn cho production/đội máy lớn.
- **PRO** và **ENTERPRISE** — TekDT cấp theo mã định danh máy. ENTERPRISE mở toàn bộ mục Settings
  nâng cao (mật khẩu, API keys, Wi-Fi hotspot, DHCP nội bộ, tự động sao lưu). Language, Drivers,
  Update và About dùng được ở mọi hạng.

- **Machine fingerprint:** **Settings → About → Machine Fingerprint**; gửi cho TekDT để cấp/nâng
  giấy phép. Thay bo mạch chủ hoặc linh kiện lõi có thể đổi mã — nhờ TekDT cấp lại.
- **Kích hoạt lần đầu** cần mạng; các lần sau chạy offline được.
- **Update:** **Settings → Update** tự kiểm tra khi mở nếu có mạng, hoặc bấm **Check for updates**.
  Có kênh **Beta** và **Stable**, gói `.MSI` trên Windows hoặc `.DEB` trên Linux họ Debian, tiến
  trình tải kèm tốc độ/dung lượng, tự cài sau khi tải, chọn nơi lưu, dọn file cài và kiểm tra
  toàn vẹn trước khi áp dụng.
- **Hỗ trợ:** khi có mạng, widget hỗ trợ trong Settings tự kèm mã định danh máy, phiên bản và hạng
  giấy phép; mất mạng widget tự ẩn.

---

## Bảo mật, thay đổi hệ thống & giới hạn

SEZOY biến máy chủ thành máy chủ triển khai mạng. Mọi thay đổi xuất phát từ ba việc: máy khách
boot mạng, máy khách đọc nội dung ISO từ network disk của máy chủ, và dashboard chạy qua HTTPS.

| Thành phần | SEZOY thay đổi gì | Vì sao | Hoàn tác |
|---|---|---|---|
| **Chứng chỉ HTTPS** | Cài chứng chỉ tự ký riêng của máy vào trust store Windows | Trình duyệt và trình tải app tin `https://…:5893` | Xoá tay khỏi trusted root store (`CN=TekDT Server`) |
| **Bộ lọc gói Wi-Fi** | Thành phần **WinDivert** tuỳ chọn, cài khi bạn đồng ý; chỉ xem gói yêu cầu địa chỉ liên quan boot | Máy khách boot qua Wi-Fi trong khi Windows vẫn chia sẻ kết nối | Bộ lọc nhả khi dừng server; xoá được ở tab Remove |
| **Firewall** | Thêm rule mang tên SEZOY cho chương trình của nó | Dashboard, trình tải và màn hình remote nhận kết nối vào | Chỉ chạm rule mang đúng tên SEZOY |
| **Network disk** | Máy khách đọc ISO gốc theo từng phần qua mạng; không có shared folder | Đọc theo nhu cầu, không copy ISO | Kết nối kết thúc khi dừng Boot Server |

- **Hai key tách biệt:** key kết nối HTTPS `Keys\tls_private_key.pem` là duy nhất theo máy; key
  giấy phép `Keys\private_key.pem` tách riêng và không bao giờ dùng cho TLS. Dùng key dùng thử
  dùng chung làm key HTTPS bị từ chối.
- **Phạm vi chứng chỉ:** chứng chỉ là leaf chỉ cho máy chủ này (`CA:FALSE`); không thể cấp chứng
  chỉ cho tên miền khác. Ai giữ file key có thể giả mạo địa chỉ máy chủ — bảo vệ như mật khẩu.
- **Sao lưu vault:** key HTTPS được sao lưu trong vault mã hoá của SEZOY; sau khi xác nhận có thể
  xoá bản trên đĩa và SEZOY tự khôi phục khi cần. Ghi đè file key ngoài SEZOY sẽ bị phát hiện và
  khôi phục từ vault.
- **Linux:** không có trust store Windows hay WinDivert; key nằm ở `/opt/sezoy/Keys/`; bản cài mở
  cổng `ufw` khi có; `45585/UDP` không bao giờ tự mở.
- **Trên máy khách vừa cài:** chứng chỉ máy chủ được tin (cho tải app), tác vụ một lần tự xoá cài
  app đã chọn và một service chờ lệnh điều khiển từ xa — chỉ áp dụng cho máy bạn đã triển khai.
  Trong Windows, điều khiển từ xa luôn cần người dùng máy khách đồng ý.
- **SEZOY không bao giờ:** thêm service tự khởi động ngoài máy chủ; sửa ISO gốc khi triển khai
  bình thường; giải mã hay giả mạo lưu lượng trong bộ lọc gói; cấp chứng chỉ cho tên miền khác.
- **Giới hạn đã biết:** gỡ SEZOY chưa tự xoá chứng chỉ khỏi trust store và rule firewall; file
  WinDivert chưa tự xoá; trình duyệt dùng trust store riêng vẫn có thể cảnh báo chứng chỉ; vault
  chưa tự sao lưu — hãy lên lịch backup; key dùng thử dùng chung giữa các bản trial (key HTTPS thì không).
- **Tự kiểm tra 5 phút:** xem `CN=TekDT Server` trong trusted root store và xác nhận `CA:FALSE`;
  liệt kê rule firewall mang tên SEZOY; xác nhận cổng `3260` và `10809` đang nghe khi Boot Server
  chạy; kiểm WinDivert chỉ khi Wi-Fi boot chạy; dùng **Prepare environment** ở **Settings → About**
  để xem trạng thái từng bước.

---

## Xử lý sự cố nhanh

| Triệu chứng | Kiểm tra theo thứ tự |
|---|---|
| **Không lên menu boot** | Đúng nguồn boot (mục mạng, rút USB thừa); Boot Server chạy + đúng NIC; ghim lại phương thức về `auto` sau ba lần lỗi; đổi cổng hoặc thử máy khác |
| **Máy vào WinPE nhưng không kết nối** | Boot Server truy cập được từ máy khác; cổng firewall mở (Linux mở `45585` tay); cùng subnet; khởi động lại máy khách sau khi đổi IP máy chủ |
| **Không thấy ổ cài** | Đã tải gói driver ổ đĩa ở Settings → Drivers; ổ hiện trong firmware với RAID/AHCI khớp; VM đã gắn ổ/controller; nghi phần cứng thì thử ổ khác |
| **Secure Boot chặn ISO Linux không chữ ký** | Ghi nhận fingerprint kernel một lần qua MOK; ISO có chữ ký boot thẳng; sau cập nhật firmware xoá MOK hint phía máy chủ rồi ghi nhận lại |
| **Windows 11 từ chối TPM/RAM/CPU (Microsoft Setup)** | Bật nhóm bỏ kiểm tra phần cứng trong preset; tuyến SEZOY bỏ qua các kiểm tra này — xem lại preset |
| **Kẹt màn hình setup lần đầu** | Sửa lỗi validation preset; bật bỏ qua mạng/tài khoản online; ẩn màn hình OEM/Wi-Fi; kiểm quy tắc đặt tên tài khoản |
| **Thiếu ứng dụng đã chọn** | Máy đích có mạng lúc đăng nhập đầu; app nằm trong preset của máy (tick ở Bước 3 chỉ vào preset mặc định); patch đã nhúng; checksum gói custom khớp |
| **Điều khiển từ xa đen/mất ngay** | Mở lại cửa sổ toàn màn hình cho WinPE; trong Windows người dùng phải đồng ý; sau reboot ở chế độ `once` phải tạo phiên mới; xác nhận máy online |
| **Trình duyệt cảnh báo chứng chỉ** | Chờ một chu kỳ khởi động lại sau cài lần đầu; cho phép cài vào trust store; đổi địa chỉ máy chủ (chứng chỉ tự tạo sinh lại, key riêng thì không); trình duyệt khác có thể dùng store riêng |
| **Máy báo lỗi giữa chừng** | Đọc Error Log của máy trước; lấy đuôi log chi tiết qua Get File; sửa đúng một nguyên nhân, thử lại một máy; lỗi phần cứng lặp lại → chạy HWDiag |

Thêm triệu chứng và cách sửa từng bước: <https://tekdt.org/docs> → **Common problems**.

---

## Repository này chứa gì

| Đường dẫn | Nội dung |
|---|---|
| [`README.md`](README.md), [`README.vi.md`](README.vi.md) | Hướng dẫn này (English / Tiếng Việt) |
| [`videos/`](videos/README.md) | 20 video hướng dẫn (10 tập × EN/VI), ảnh xem trước, 44 file phụ đề, metadata |
| [`logo-256.png`](logo-256.png) | Logo SEZOY |
| [`linux_distros.json`](linux_distros.json) | Catalog bản phân phối Linux dùng cho dashboard |
| [`update_linux_distros.py`](update_linux_distros.py), [`.github/workflows/update-distros.yml`](.github/workflows/update-distros.yml) | Cập nhật catalog tự động |
| [`LICENSES/`](LICENSES/) | EULA, Privacy Policy và thông báo bên thứ ba của SEZOY |
| [**Releases**](https://github.com/tekdt/sezoybin/releases) | `SEZOY_beta.msi` (kênh Beta) và `SEZOY.msi` (kênh Stable khi phát hành) |

### Ghi công video

Nhạc nền trong chuỗi video hướng dẫn theo giấy phép **Creative Commons Attribution 4.0
International (CC BY 4.0)** — <https://creativecommons.org/licenses/by/4.0/>:

- **"Deliberate Thought"** — Kevin MacLeod (incompetech.com)
- **"Wallpaper"** — Kevin MacLeod (incompetech.com)
- **"Inspired"** — Kevin MacLeod (incompetech.com)

Licensed under Creative Commons: By Attribution 4.0 License. Video dùng ảnh chụp UI thật của
SEZOY; không vẽ lại giao diện sản phẩm bằng AI.

---

## Liên kết

- **Tài liệu:** <https://tekdt.org/docs>
- **Kênh YouTube:** <https://www.youtube.com/@TekDT-org>
- **SEZOY Creator (mã nguồn mở, MIT):** <https://github.com/tekdt/sezoy-creator>
- **Technician Area (Internet mode):** <https://tekdt.org/saas>
- **Bản phát hành:** <https://github.com/tekdt/sezoybin/releases>
