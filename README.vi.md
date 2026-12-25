<p align="center">
  <img src="logo-256.png" alt="SEZOY" width="128">
</p>

<h1 align="center">SEZOY</h1>

<p align="center"><strong>Phần mềm cài Windows cho kỹ thuật viên và cửa hàng sửa chữa. Một bảng điều khiển trên trình duyệt tạo USB boot, boot máy qua mạng và chạy cài Windows tự động.</strong></p>

<p align="center"><a href="README.md">English</a> | <strong>Tiếng Việt</strong></p>

<p align="center"><a href="https://tekdt.org/download">Tải về</a> · <a href="https://tekdt.org/docs">Tài liệu</a> · <a href="#video-hướng-dẫn">Video hướng dẫn</a> · <a href="https://github.com/tekdt/sezoybin/releases">Bản phát hành</a></p>

---

## SEZOY làm gì

SEZOY là phần mềm triển khai Windows của TekDT. Phần mềm chạy trên một máy Windows 10/11 64-bit hoặc một máy Linux họ Debian, và bạn điều khiển từ trình duyệt web. Máy đích không cần cài sẵn gì: máy boot từ USB hoặc từ mạng, nhận cấu hình Windows bạn đã lưu, rồi cài đặt trong lúc bạn theo dõi trên dashboard.

SEZOY đảm nhận ba việc:

1. **Đưa máy đích vào môi trường cài đặt** từ USB, qua LAN hoặc Wi-Fi, hoặc qua Internet.
2. **Áp dụng cấu hình Windows đã lưu** để máy đi qua các màn hình cài đặt mà không cần bấm tay.
3. **Theo dõi và điều khiển máy** trong lúc cài: tiến trình trực tiếp, xem màn hình và đọc log.

Kỹ thuật viên, cửa hàng sửa chữa và đội IT nhỏ dùng SEZOY. Phần mềm chuẩn bị bản cài Windows; phần mềm không sửa chữa bản Windows đang chạy.

Tài liệu đầy đủ: <https://tekdt.org/docs>.

### Ba cách đưa dữ liệu cài đặt tới máy

| Cách | Máy đích ở đâu | Cách boot |
|---|---|---|
| **USB** | Bất kỳ đâu, không cần mạng | Từ USB do SEZOY tạo |
| **LAN hoặc Wi-Fi** | Cùng mạng nội bộ hoặc cùng điểm truy cập Wi-Fi | PXE hoặc HTTP Boot từ Boot Server của SEZOY |
| **Internet mode** | Bất kỳ đâu có Internet | Từ USB đã chuẩn bị hoặc ổ trong; dữ liệu đi qua cổng 443 và 80 theo tài khoản SEZOY của bạn |

<details>
<summary><strong>Video: SEZOY làm gì (2:11)</strong></summary>

<a href="videos/what-is-sezoy_vi.mp4"><img src="videos/previews/what-is-sezoy.gif" alt="SEZOY làm gì"></a>

English: [watch](videos/what-is-sezoy_en.mp4) · [subtitles](videos/subtitles/what-is-sezoy_en.srt)  
Tiếng Việt: [xem](videos/what-is-sezoy_vi.mp4) · [phụ đề](videos/subtitles/what-is-sezoy_vi.srt)

</details>

---

## Cài SEZOY

Tải bản cài từ [trang Tải về](https://tekdt.org/download) hoặc trang [Bản phát hành](https://github.com/tekdt/sezoybin/releases).

| Nền tảng | Gói | Ghi chú |
|---|---|---|
| Windows 10/11 x64 | `.msi` / `.exe` | Cài theo từng người dùng, sau đó chạy SEZOY bằng quyền Administrator để mở cổng DHCP 67 và TFTP 69. |
| Trình quản lý gói Windows | WinGet, Chocolatey | Mã gói có trong tài liệu. |
| Linux (beta, họ Debian) | `SEZOY-beta.deb` | Chạy `sudo apt install ./SEZOY-beta.deb`, sau đó `sudo systemctl enable --now sezoy`. Chạy bằng root. |

- **Lần mở đầu tiên cần Internet** để kích hoạt một lần và tải công cụ. Sau đó SEZOY chạy offline.
- Giấy phép **FREE** tích hợp sẵn khởi động không cần xin key.
- Mở dashboard tại `https://localhost:5893/dashboard/` trên máy chủ, hoặc `https://<server-ip>:5893/dashboard/` từ máy khác trong mạng.
- Trên Windows, lần chạy đầu hỏi cách tạo chứng chỉ HTTPS (dùng key riêng hay SEZOY tự tạo) và có cài vào trust store Windows không.
- Trên Linux, chạy bằng root với `sudo sezoy --no-delay` hoặc qua unit `sezoy`. Lần chạy đầu trong terminal hỏi cùng câu hỏi TLS. Với máy chủ không có màn hình, đặt key trong `/opt/sezoy/Keys/` trước khi chạy.

<details>
<summary><strong>Video: Cài đặt và chạy lần đầu (3:15)</strong></summary>

<a href="videos/install-and-first-run_vi.mp4"><img src="videos/previews/install-and-first-run.gif" alt="Cài đặt và chạy lần đầu"></a>

English: [watch](videos/install-and-first-run_en.mp4) · [subtitles](videos/subtitles/install-and-first-run_en.srt)  
Tiếng Việt: [xem](videos/install-and-first-run_vi.mp4) · [phụ đề](videos/subtitles/install-and-first-run_vi.srt)

</details>

### Cổng máy chủ sử dụng

| Cổng | Giao thức | Mục đích |
|---|---|---|
| 67 | UDP | DHCP / ProxyDHCP |
| 69 | UDP | TFTP cho PXE boot |
| 5893 | TCP (HTTPS) | Dashboard, API, tài liệu API và tải gói cập nhật |
| 6824 | TCP (HTTP) | File boot mạng, file trong ISO và stream ISO |
| 3260 | TCP | Network disk cho máy khách cài Windows |
| 10809 | TCP | Network disk cho máy khách boot Linux |
| 45585 | UDP | Giúp máy khách tìm lại máy chủ khi địa chỉ máy chủ đổi. SEZOY không tự mở cổng này; trên Linux mở tay khi cần. |

Dashboard luôn nghe cổng 5893. Dịch vụ boot nghe trên card mạng chọn ở Bước 1.

---

## Workflow 3 bước

Dashboard web là một ứng dụng một trang tại `https://localhost:5893/dashboard/`, tổ chức việc triển khai thành ba bước.

<details>
<summary><strong>Video: Tạo USB và boot qua mạng (2:45)</strong></summary>

<a href="videos/usb-and-network-boot_vi.mp4"><img src="videos/previews/usb-and-network-boot.gif" alt="Tạo USB và boot qua mạng"></a>

English: [watch](videos/usb-and-network-boot_en.mp4) · [subtitles](videos/subtitles/usb-and-network-boot_en.srt)  
Tiếng Việt: [xem](videos/usb-and-network-boot_vi.mp4) · [phụ đề](videos/subtitles/usb-and-network-boot_vi.srt)

</details>

### Bước 1: Boot Device hoặc Boot Server

Chỉ một chế độ hoạt động tại một thời điểm.

**Chế độ USB Drive**

- Chọn USB đang cắm. Danh sách có thể gồm cả ổ trong, nên kiểm tra ổ đã chọn.
- Chọn **GPT (UEFI)** hoặc **MBR (Legacy BIOS)** và định dạng: exFAT, NTFS hoặc FAT32.
- Lấp đầy dung lượng trống, lược edition Windows không cần, chọn theme boot và chọn phần mềm đi kèm.
- Tự chọn ổ (Auto Disk Selection) hỗ trợ No, FIRST, MAX, MIN, CLOSEST và DISKID (chỉ chế độ SEZOY).

**Chế độ Boot Server**

- Chọn card mạng hướng tới máy khách. Chỉ tick **Show virtual adapters** với VMware, Hyper-V hoặc NIC ảo khác.
- PXE (TFTP) và HTTP Boot (TCP 6824) khởi động cùng Boot Server.
- Chế độ DHCP đặt ở **Settings → DHCP**: ProxyDHCP (mặc định), Full DHCP hoặc External.
- **Wi-Fi AP Boot:** khi máy không có card Ethernet và card Wi-Fi hỗ trợ chế độ access point, SEZOY hiện mục Wi-Fi Access Point. Windows cần add-on WinDivert; Wi-Fi AP Boot đang thực nghiệm trên Linux.
- Cấu hình bị khoá khi Boot Server đang chạy. Bấm **Stop Boot Server** để chỉnh.

### Bước 2: Quản lý ISO

| Tab | Tác dụng |
|---|---|
| **ISO List** | Dùng ISO có sẵn trên máy: thêm hoặc xoá file, chọn edition Windows, bật hoặc tắt `tekdt-hwdiag-live-linux.iso` |
| **Microsoft download** | Chọn edition, language và architecture rồi tải ISO Windows 10/11 chính hãng (chỉ máy chủ Windows) |
| **Fido Script** (chỉ máy chủ Windows) | Tải nhiều phiên bản Windows qua Fido; ẩn trên Linux. Tránh gửi yêu cầu liên tục vì Microsoft có thể chặn tạm |
| **Linux Distro** (cần Internet) | Duyệt distribution, edition và version từ catalog Linux của SEZOY; ISO Linux luôn boot ở chế độ Manual |

**Deployment Mode cho edition Windows**

| Chế độ | Chuyện gì xảy ra khi cài | Nên dùng khi |
|---|---|---|
| **SEZOY**, mặc định | SEZOY tự phân vùng ổ, áp image Windows, nạp driver khớp, áp thiết lập hệ thống bạn đã lưu và hỗ trợ Auto Disk Selection | Cài hàng loạt, không chạm tay, đã cấu hình trong Unattend Generator |
| **Microsoft Setup (Standard Setup)** | Chạy `setup.exe` gốc của ISO với phân vùng nâng cao, hỗ trợ unattend đầy đủ, Data Image và bỏ kiểm tra phần cứng Windows 11 | Khi cần quy trình setup gốc của Microsoft hoặc kiểm soát thủ công |

Trên USB, mỗi ISO nhận một chế độ (nút radio). Trên Boot Server, có thể tick nhiều chế độ; Deployment Profile của từng máy khách quyết định chế độ dùng khi boot.

Gắn một preset cho mỗi ISO Windows ở cột install-mode. ISO không có preset sẽ dừng và chờ bấm tay khi boot.

### Bước 3: Ứng dụng sau cài

Duyệt catalog WinGet trên dashboard. Tìm kiếm, lọc theo danh mục, rescan và tick gói ở **Browse Catalog**, xem lại ở **Selected Packages**, rồi bấm **Create** (hoặc **Start creating**). Các tick ở đây áp dụng cho hai preset mặc định (*Default SEZOY* và *Default Standard Setup*); preset tuỳ chỉnh giữ danh sách ứng dụng riêng.

### Cài đặt không cần bấm tay

1. Mở **Unattend Generator**, cấu hình bản cài và bấm **Save Preset**.
2. Mở **Deployment Profiles**, tạo profile trỏ tới preset đó, kèm điều kiện phần cứng và thứ tự ưu tiên.
3. Gắn preset cho ISO ở Bước 2 rồi bấm **Create**.

Máy khách khi boot lấy profile khớp đầu tiên và cài đặt không cần bấm gì.

---

## Boot qua mạng và Wi-Fi

### Chế độ DHCP (Settings → DHCP)

| Chế độ | Hành vi | Dùng khi |
|---|---|---|
| **ProxyDHCP** (mặc định) | Không cấp địa chỉ IP. Chế độ này trả lời yêu cầu boot PXE và HTTP, chỉ chỗ lấy file boot trong khi router vẫn cấp địa chỉ. | LAN thông thường đã có router hoặc DHCP server |
| **Full DHCP** | Cấp địa chỉ cho mọi máy khách trên card mạng đã chọn (pool mặc định `.100` đến `.250`) và cung cấp router, DNS. Không tự phát hiện xung đột. | Chỉ dùng dây trực tiếp, switch cô lập hoặc lab riêng. Không đặt cạnh DHCP server khác |
| **External DHCP** | SEZOY không cấp địa chỉ. Bạn khai báo địa chỉ máy chủ boot và tên file boot trên router hoặc DHCP server hiện có. | Mạng quản trị cần router giữ quyền cấp phát |

- Pool địa chỉ, địa chỉ router và name server đặt ở **Settings → DHCP**. Dải không hợp lệ bị từ chối kèm thông báo rõ ràng.
- **Wi-Fi AP Boot luôn dùng Full DHCP** cho máy khách không dây (`192.168.137.x` trên Windows), kể cả khi mạng dây dùng ProxyDHCP. Hãy quy hoạch subnet đó riêng.

<details>
<summary><strong>Video: Mạng, DHCP và Wi-Fi (3:31)</strong></summary>

<a href="videos/network-settings-and-wifi_vi.mp4"><img src="videos/previews/network-settings-and-wifi.gif" alt="Mạng, DHCP và Wi-Fi"></a>

English: [watch](videos/network-settings-and-wifi_en.mp4) · [subtitles](videos/subtitles/network-settings-and-wifi_en.srt)  
Tiếng Việt: [xem](videos/network-settings-and-wifi_vi.mp4) · [phụ đề](videos/subtitles/network-settings-and-wifi_vi.srt)

</details>

### Wi-Fi AP Boot

- Mặc định máy chủ phát SSID `SEZOY_Boot` với mật khẩu `00000000`. Đổi cả hai trong **Settings → WiFi Network** trước khi dùng ở nơi công cộng hoặc đông người.
- Máy khách nhận địa chỉ từ Full DHCP không dây của SEZOY rồi tải file boot qua Wi-Fi.
- Máy khách cần hỗ trợ **UEFI HTTP Boot**, và máy chủ cần card Wi-Fi hỗ trợ access point. Legacy PXE qua Wi-Fi không được hỗ trợ.
- **Settings → WiFi Network** có công tắc tổng, mặc định bật. Có thể phục vụ máy khách có dây và không dây cùng lúc; access point dùng subnet riêng còn mạng dây vẫn là đường chính.
- Windows cần add-on **WinDivert** cho Wi-Fi AP Boot. PXE và HTTP Boot có dây không cần add-on này. Wi-Fi AP Boot đang thực nghiệm trên Linux; thử một máy trước.

### Phương thức boot, Secure Boot và truy cập ISO

- **Phương thức boot UEFI:** `auto` (mặc định), `SNP-only` hoặc `Full iPXE`. Legacy BIOS luôn nhận file boot legacy. Có thể ghim phương thức theo MAC. Máy lỗi boot mạng ba lần liên tiếp sẽ tự chuyển sang `Full`.
- **ISO Linux không chữ ký khi bật Secure Boot:** ghi nhận fingerprint kernel một lần qua màn hình MOK (`M`, enroll hash from disk, reboot). Sau khi cập nhật hoặc reset firmware, xoá dấu phía máy chủ ở **Dashboard → Clients → Clear MOK hints** rồi ghi nhận lại.
- **Dung lượng:** máy khách đọc ISO theo từng phần qua mạng. Với mỗi ISO Windows, SEZOY chuẩn bị một file boot (thường vài trăm MB). Không di chuyển hoặc xoá ISO khi máy khách đang boot.
- **Xem nội dung ISO:** mở `https://localhost:5893/isos` (hoặc `https://<server-ip>:5893/isos`) để duyệt thư mục, tìm file, tải từng file hoặc copy link trực tiếp.
  - Link file: `http://<server-ip>:6824/iso/<position>/<file-path>`
  - Toàn bộ ISO: `http://<server-ip>:6824/mount_iso/<position>/<name>`
  - Gói cập nhật: `https://<server-ip>:5893/api/packages/download/<file>`

---

## Cài Windows tự động

Cấu hình bản cài một lần trên máy chủ; mọi máy đích nhận cùng một quy trình.

### Preset

Preset gom toàn bộ câu trả lời setup Windows dưới một tên: ngôn ngữ, tài khoản, bố cục ổ, màn hình bỏ qua và ứng dụng. **Default SEZOY** là preset chính; **Default Standard Setup** theo tuyến Microsoft Setup. Tạo preset riêng cho từng nhóm máy, lưu, load, cập nhật hoặc xoá, và xuất XML để xem chính xác máy sẽ nhận gì. Bảng kiểm tra báo lỗi như trùng tài khoản hoặc thiếu thông tin domain.

Preset quyết định ba phần của bản cài:

- **Thiết lập hệ thống** trước khi Windows boot lần đầu: quyền riêng tư, giới hạn thu thập dữ liệu, đăng ký OEM, tìm kiếm và đồng bộ.
- **Câu trả lời setup Windows:** tài khoản, tự đăng nhập, màn hình setup bỏ qua, xoá ứng dụng cài sẵn và lệnh chạy lần đăng nhập đầu.
- **Danh sách ứng dụng** để bộ cài biết có cần chạy bước cài ứng dụng sau hay không.

### Deployment Profiles

Profile gồm điều kiện phần cứng, một preset và một số ưu tiên. Khi boot, máy khách gửi thông tin phần cứng. Máy chủ duyệt profile từ ưu tiên cao xuống thấp và áp dụng profile khớp đầu tiên. Máy không khớp gì sẽ rơi xuống profile mặc định cuối danh sách.

Điều kiện gồm hãng, model, CPU, RAM và dung lượng ổ, tiền tố MAC, PCI vendor và device, và dải IP. **Test Match** mô phỏng máy trước khi boot máy thật.

<details>
<summary><strong>Video: Profiles, cài tự động và app catalog (4:09)</strong></summary>

<a href="videos/profiles-and-unattended_vi.mp4"><img src="videos/previews/profiles-and-unattended.gif" alt="Profiles, cài tự động và app catalog"></a>

English: [watch](videos/profiles-and-unattended_en.mp4) · [subtitles](videos/subtitles/profiles-and-unattended_en.srt)  
Tiếng Việt: [xem](videos/profiles-and-unattended_vi.mp4) · [phụ đề](videos/subtitles/profiles-and-unattended_vi.srt)

</details>

### Auto Disk Selection (chỉ chế độ SEZOY)

| Quy tắc | Chọn |
|---|---|
| **No automatic choice** | Hiện màn hình chọn ổ thủ công |
| **FIRST** | Ổ có ID thấp nhất |
| **MAX / MIN** | Ổ lớn nhất hoặc nhỏ nhất |
| **CLOSEST** | Ổ có dung lượng gần giá trị bạn nhập nhất |
| **DISKID** | Một ID ổ cụ thể |

Chế độ tự động phân vùng lại ổ đã chọn và ghi đè không hỏi lại. Kiểm tra quy tắc trước khi bật; với máy làm một lần, nên chọn ổ thủ công.

### Màn hình setup, quyền riêng tư và bỏ qua mạng

- Ẩn màn hình đăng ký OEM, màn hình ép tài khoản online (kể cả Windows 11 24H2 trở lên) và màn hình Wi-Fi để dùng tài khoản cục bộ.
- Tuỳ chọn quyền riêng tư áp dụng trước khi Windows khởi động: dữ liệu chẩn đoán cơ bản, tắt advertising ID, SmartScreen, gợi ý tìm kiếm, đồng bộ OneDrive và Cortana.
- Bỏ qua mạng hai lớp cho phép setup hoàn tất với tài khoản cục bộ và không cần Internet. Tuỳ chọn **Prevent automatic BitLocker device encryption** tránh rắc rối recovery key trên máy ảo và lab.
- **Tài khoản:** tên và mật khẩu tuỳ chọn, hoặc bật built-in Administrator. Tài khoản được tạo tạm quyền administrator để cài ứng dụng sau, rồi hạ xuống nhóm bạn chọn. Tối đa 20 ký tự, không kết thúc bằng dấu chấm, tránh tên hệ thống (`Administrator`, `Guest`, `System`). Ký tự cấm: `/ \ [ ] : ; | = , + * ? < > "`.
- **Xoá ứng dụng cài sẵn:** chạy lúc đăng nhập đầu. Notepad, Calculator, Paint và Snipping Tool được bảo vệ trừ khi tick **Allow removing Essential apps**. Trên Windows 11 24H2 trở lên, việc xoá có thể lỗi hoặc Windows Update cài lại; thử một máy trước.
- **Bố cục ổ (chế độ Microsoft Setup):** các loại phân vùng ESP, MSR, Windows, Recovery và Data; preset nhanh UEFI và Legacy; Data Images (`secondary.wim`) cần phân vùng đích, đường dẫn image nguồn và image index. Giữ Recovery ở cuối ổ.
- **Bỏ kiểm tra phần cứng Windows 11 (chỉ Microsoft Setup):** bỏ qua TPM 2.0, Secure Boot, RAM, dung lượng ổ, số nhân CPU, dung lượng ổ OS, kích thước màn hình, WinSAT và compatibility exchange. Chế độ SEZOY bỏ qua toàn bộ các kiểm tra này.

### Các pha chạy script

| Pha | Chạy khi | Quyền | Phù hợp cho |
|---|---|---|---|
| **System** | Boot Windows đầu tiên, trước màn hình setup | System (cao nhất) | Driver, thiết lập hệ thống, file cấu hình dùng chung |
| **DefaultUser** | Cùng lần boot đầu | Template tài khoản mới | Cấu hình mà mọi tài khoản tạo sau đều kế thừa |
| **UserOnce** | Đúng một lần ở lần đăng nhập đầu của mỗi tài khoản | Tài khoản đó | Kích hoạt, tác vụ nền, dọn file |
| **FirstLogon** | Sau màn hình setup, khi người dùng đăng nhập | Người dùng vừa đăng nhập | Cấu hình theo người dùng và kiểm tra triển khai |

Script đặt sai pha có thể lỗi âm thầm. Hãy khớp công việc với quyền cần thiết.

---

## Ứng dụng và driver

### Ứng dụng cài sau Windows

- **WinGet** cài ở lần đăng nhập đầu qua một trong ba phương thức: **AppX** (app WinGet đầy đủ, đầy đủ nhất), **PowerShellGet** (chậm hơn, chạy trên Windows Server 2022 và tự nhận diện) và **Portable** (tính năng rút gọn). SEZOY kiểm tra từng gói. Máy đích cần mạng ở bước này; bản cài hoàn toàn offline sẽ bỏ qua.
- **Microsoft Update Catalog:** tìm patch theo số KB, phân loại security, critical, regular hoặc rollup, và thêm vào bản cài offline để máy có patch ngay từ lần boot đầu.
- **Custom Catalog:** installer của riêng bạn với kiểm tra checksum bắt buộc, tham số cài đặt định trước, tag và thứ tự phụ thuộc. Ứng dụng cài bằng quyền system, nên chỉ thêm gói đã được quản trị viên duyệt.

### Driver

- **Gói bắt buộc:** driver ổ đĩa (AHCI, NVMe, RAID) để WinPE thấy ổ, cơ sở dữ liệu driver tổng hợp, và driver Wi-Fi cho laptop boot qua Wi-Fi. SEZOY tự tải gói bắt buộc còn thiếu.
- **Khuyến nghị:** USB 3.0 và 3.1, touchpad và Wi-Fi để tương thích tốt hơn.
- Tải gói ở **Settings → Drivers** (chọn tất cả, có tiến trình từng gói) trước khi tạo thiết bị. Khi cài, SEZOY chỉ gửi driver khớp phần cứng máy đích, rồi cài nốt phần còn lại lúc đăng nhập đầu. Cách này tránh nạp driver không liên quan vào RAM và giúp WinPE boot nhanh hơn.

---

## Chẩn đoán, theo dõi và điều khiển từ xa

### Chẩn đoán phần cứng (TekDT HWDiag)

Bộ **TekDT HWDiag** Live Linux boot từ ISO Linux không cần cài hệ điều hành. Bộ kiểm tra bàn phím, loa, micro, CPU, disk SMART và đọc/ghi, RAM (memtest86+), màu và độ sáng màn hình, Ethernet hoặc Wi-Fi. Bộ hỗ trợ **Live Injection**: gói công cụ thêm ở định dạng archive Ventoy hoặc iVentoy, với thư mục `sysroot` ở gốc archive. Bật ISO chẩn đoán ở **Bước 2 → ISO List** và chẩn đoán trước khi cài.

### Dashboard theo dõi

- Từ máy khác: `https://<server-ip>:5893/monitor`
- Trên máy chủ: `https://127.0.0.1:5893/dashboard/monitor`
- Qua Wi-Fi của SEZOY: `https://192.168.137.1:5893/monitor`

Mỗi máy khách hiển thị ảnh màn hình trực tiếp, địa chỉ MAC và IP, trạng thái hiện tại (đã kết nối, đang chuẩn bị, đang cài) và phần trăm hoàn thành từng giai đoạn.

### Điều khiển từ xa, lệnh và log

- **Trong WinPE:** điều khiển toàn màn hình trên trình duyệt, không cần cài gì trên máy khách.
- **Trong Windows:** SEZOY cài một helper nhỏ chờ lệnh. Mỗi lần kết nối hiện hộp thoại đồng ý cho người dùng máy khách ("Allow this remote connection?"). Từ chối là huỷ ngay. Chế độ lưu là **once** (mất sau khi khởi động lại) hoặc **ask again at every boot**.
- **Lệnh:** tắt hoặc khởi động lại, Continue (tiếp tục WinPE đang tạm dừng), dòng lệnh tuỳ ý và **Get File** (lấy file văn bản hoặc log từ máy khách, tối đa 2000 dòng, mặc định 500 dòng cuối).
- **Log:** **Status Logs** ghi lịch sử trạng thái, thời gian, tiến trình và thông điệp. **Error Logs** ghi chi tiết lỗi. Xem error log trước khi thử lại.

---

## Sao lưu, báo cáo và API key

<details>
<summary><strong>Video: Theo dõi, log, báo cáo và sao lưu (3:32)</strong></summary>

<a href="videos/monitor-logs-and-backup_vi.mp4"><img src="videos/previews/monitor-logs-and-backup.gif" alt="Theo dõi, log, báo cáo và sao lưu"></a>

English: [watch](videos/monitor-logs-and-backup_en.mp4) · [subtitles](videos/subtitles/monitor-logs-and-backup_en.srt)  
Tiếng Việt: [xem](videos/monitor-logs-and-backup_vi.mp4) · [phụ đề](videos/subtitles/monitor-logs-and-backup_vi.srt)

</details>

- **Sao lưu và phục hồi:** lên lịch tự động hằng ngày, hằng tuần (khuyến nghị) hoặc hằng tháng; giới hạn số bản giữ lại; tạo bản sao lưu thủ công. Khoá database được mã hoá và lưu cùng SEZOY. Nếu file mật khẩu không nằm trong bản sao lưu, bạn phải cung cấp thủ công khi phục hồi. Nên giữ một bản sao lưu ngoài máy chủ.
- **Báo cáo và mở rộng:** dashboard hiển thị tổng số máy đã triển khai, tác vụ đang chạy, trạng thái hệ thống và thời gian, trạng thái, kết quả từng lần chạy. Khi đã có thiết bị boot, ISO, gói driver đầy đủ và preset chính xác, SEZOY có thể cài nhiều máy cùng lúc; theo dõi từng máy và can thiệp khi có lỗi. Số máy khách đồng thời phụ thuộc hạng giấy phép.
- **API access keys:** tạo key ở **Dashboard → Settings → API Keys**. Mỗi key có vùng API được phép và hạn riêng; key đã thu hồi ngừng hoạt động. Coi key như mật khẩu và thu hồi ngay nếu lộ. SEZOY kiểm tra XML tải lên trước khi dùng.
- **Audit logs** ghi hoạt động trên dashboard để xem lại sau.

---

## Internet mode

Internet mode đưa dữ liệu cài đặt và boot tới máy đích qua Internet theo tài khoản SEZOY của bạn. Máy đích không cần ở cùng LAN với máy chủ SEZOY, và chỉ dùng cổng **443 (HTTPS)** và **80 (HTTP)**.

Hai cách mang thiết bị:

- **Ghi trực tiếp vào ổ trong của máy đích.** Dùng khi bạn có mặt tại máy; từ lần boot sau máy vào SEZOY mà không cần USB.
- **Dùng USB đã chuẩn bị.** Mỗi USB mang mã truy cập riêng và chỉ chạy trên đúng một máy đã đăng ký với mã đó.

Máy đích phải duy trì kết nối trong suốt quá trình cài Windows hoặc boot Linux. Nếu mất kết nối, hãy nối lại và chạy lại từ đầu với cùng thiết bị.

<details>
<summary><strong>Video: Internet mode và tài khoản kỹ thuật (3:04)</strong></summary>

<a href="videos/internet-mode_vi.mp4"><img src="videos/previews/internet-mode.gif" alt="Internet mode và tài khoản kỹ thuật"></a>

English: [watch](videos/internet-mode_en.mp4) · [subtitles](videos/subtitles/internet-mode_en.srt)  
Tiếng Việt: [xem](videos/internet-mode_vi.mp4) · [phụ đề](videos/subtitles/internet-mode_vi.srt)

</details>

### Tài khoản kỹ thuật và Technician Area

1. Mở <https://tekdt.org/saas> và vào **Technician Area**.
2. Đăng ký với provider code, tên tài khoản, mật khẩu, email và số điện thoại, hoặc đăng nhập tài khoản đã có.
3. Cấp mã truy cập cho từng máy khách với nhãn dễ nhớ. **Mã boot chỉ hiện một lần.** Lưu lại trước khi rời trang.
4. Xem quota ở đầu trang (đã cấp và giới hạn). Nhờ nhà cung cấp tăng nếu cần. Thu hồi máy không còn dùng để giải phóng quota.

### Bạn cần chuẩn bị

- Máy tính chạy **SEZOY Creator**: Windows 10 trở lên hoặc Linux. Cần quyền administrator khi ghi vào ổ thật.
- Tài khoản kỹ thuật SEZOY.
- Thiết bị đích: USB trống, ổ ngoài hoặc ổ trong của máy đích.
- Internet tại nơi cài đặt.

### Tạo thiết bị boot bằng SEZOY Creator

**SEZOY Creator** tạo thiết bị boot cho Internet mode. Tải ở <https://tekdt.org/download>. Giao diện web của Creator chỉ chạy trên máy cục bộ và không mở ra mạng.

Đầu ra hỗ trợ: UEFI có Secure Boot và Legacy BIOS, GPT hoặc MBR, FAT32, exFAT, NTFS hoặc ext4, kiến trúc đích x86_64 hoặc ARM64, tạo từ Windows hoặc Linux.

Đăng nhập trước, rồi làm bốn bước:

1. **Chọn ổ:** USB, ổ ngoài hoặc ổ trong của máy đích. Ổ chứa hệ điều hành đang chạy không bị format lại; Creator chỉ thêm file.
2. **Cấu hình:** bảng phân vùng, định dạng phân vùng dữ liệu, kiến trúc đích và nhãn ổ. Creator tải các file boot còn thiếu.
3. **Xác nhận:** tick cả hai ô xác nhận. Đổi ổ hoặc bất kỳ tuỳ chọn nào sẽ xoá tick.
4. **Tạo:** mặc định Creator cấp mã truy cập mới. Để dùng lại thiết bị cho máy cũ, chọn mã cũ của máy (đánh dấu "already registered"). Chờ hoàn tất.

Ghi toàn bộ ổ sẽ xoá sạch dữ liệu trên đó. Kiểm tra ổ đã chọn trước khi bắt đầu.

<details>
<summary><strong>Video: Tạo thiết bị boot Internet bằng SEZOY Creator (2:38)</strong></summary>

<a href="videos/sezoy-creator_vi.mp4"><img src="videos/previews/sezoy-creator.gif" alt="Tạo thiết bị boot Internet bằng SEZOY Creator"></a>

English: [watch](videos/sezoy-creator_en.mp4) · [subtitles](videos/subtitles/sezoy-creator_en.srt)  
Tiếng Việt: [xem](videos/sezoy-creator_vi.mp4) · [phụ đề](videos/subtitles/sezoy-creator_vi.srt)

</details>

### Boot máy đích

**Cài Windows**

1. Cắm USB, trừ khi bạn đã ghi vào ổ trong.
2. Bật máy và mở menu chọn thiết bị boot (thường F12, F11 hoặc Esc). Chọn mục USB, hoặc mục SEZOY trên ổ trong.
3. Ở màn hình cài của SEZOY, kết nối Ethernet hoặc Wi-Fi và để máy kết nối.
4. Chạy cài Windows, giữ nguồn và mạng ổn định.
5. Khi xong, rút USB và khởi động lại. Máy boot Windows mới từ ổ trong.

**Boot Linux**

Cắm USB hoặc chọn mục Linux trên ổ trong, kết nối mạng ở màn hình SEZOY và vào môi trường Linux của SEZOY để kiểm tra ổ đĩa, bộ nhớ và mạng trước khi cài Windows. Dữ liệu được tải qua Internet nên giữ kết nối ổn định.

### Chuyện gì xảy ra trên máy đích

SEZOY tải một helper nhỏ lên máy đích khi máy boot qua Internet. Helper mang dữ liệu cài đặt và boot qua cổng 443 và 80, đồng thời giữ kết nối luôn sống. Bạn không cần cài hay cấu hình gì; SEZOY tự chọn đúng phiên bản cho kiến trúc của máy.

<details>
<summary><strong>Video: Boot qua Internet (2:12)</strong></summary>

<a href="videos/internet-boot_vi.mp4"><img src="videos/previews/internet-boot.gif" alt="Boot qua Internet"></a>

English: [watch](videos/internet-boot_en.mp4) · [subtitles](videos/subtitles/internet-boot_en.srt)  
Tiếng Việt: [xem](videos/internet-boot_vi.mp4) · [phụ đề](videos/subtitles/internet-boot_vi.srt)

</details>

### Mỗi mã truy cập thuộc một máy

Mỗi USB hoặc ổ đĩa mang mã truy cập riêng, và mã đó chỉ mở trên máy đã đăng ký với nó. Cắm sang máy khác sẽ không boot. Cài lại Windows xoá phân vùng boot cũ, và USB mất hoặc hỏng cũng vậy. Để dùng lại thiết bị cho **cùng** máy cũ, ghi lại bằng mã cũ của máy ở Creator Bước 4. Với máy khác, tạo thiết bị mới với mã mới.

### Sự cố Internet mode nhanh

| Triệu chứng | Cách xử lý |
|---|---|
| USB không hiện trong menu boot | Thử cổng khác, xác nhận đã tạo xong, và với Secure Boot thì chọn mục UEFI |
| USB không boot được máy khác | Mỗi thiết bị gắn một máy; tạo hoặc ghi lại bằng mã của chính máy đó |
| Mất kết nối giữa chừng | Nối lại mạng và chạy lại từ đầu với cùng thiết bị; không cần làm lại thiết bị |
| USB hỏng hoặc mất | Làm USB mới và chọn mã cũ của máy ở Bước 4 |
| Hết lượt tạo thiết bị | Xem quota còn lại trong menu tài khoản Creator và nhờ nhà cung cấp tăng |
| Quên mật khẩu tài khoản | Dùng đường khôi phục mật khẩu của tài khoản SEZOY, hoặc hỏi nhà cung cấp |

---

## Giấy phép và cập nhật

SEZOY cấp phép theo từng máy chủ, gồm ba hạng:

- **FREE** là bản dùng thử tích hợp. Mở app là chạy, không cần xin key. Giới hạn: tối đa **8000 giờ** chạy và tối đa **2 máy khách boot đồng thời**; máy thứ ba bị chặn kèm thông báo dùng thử. **30 ngày đầu** chạy như ENTERPRISE; sau đó áp giới hạn trên. FREE là bản dùng thử; với đội máy production, dùng PRO hoặc ENTERPRISE.
- **PRO** và **ENTERPRISE** do TekDT cấp theo mã định danh máy. ENTERPRISE mở toàn bộ mục Settings nâng cao: mật khẩu, API keys, Wi-Fi hotspot, DHCP nội bộ và tự động sao lưu. Language, Drivers, Update và About dùng được ở mọi hạng.

- **Machine fingerprint:** **Settings → About → Machine Fingerprint**. Gửi mã này cho TekDT để cấp hoặc nâng giấy phép. Thay bo mạch chủ hoặc linh kiện lõi khác có thể đổi mã; nhờ TekDT cấp lại.
- **Kích hoạt lần đầu** cần mạng. Các lần sau chạy offline được.
- **Update:** **Settings → Update** tự kiểm tra khi mở nếu có mạng, hoặc bấm **Check for updates**. Chọn kênh **Beta** hoặc **Stable**. Gói là `.MSI` trên Windows hoặc `.DEB` trên Linux họ Debian. Màn hình hiển thị tiến trình tải, tốc độ và dung lượng, tự cài sau khi tải, và kiểm tra toàn vẹn trước khi áp dụng.
- **Hỗ trợ:** khi có mạng, widget hỗ trợ trong Settings tự kèm mã định danh máy, phiên bản và hạng giấy phép. Mất mạng widget tự ẩn.

---

## Bảo mật và thay đổi hệ thống

SEZOY biến máy chủ thành máy chủ triển khai mạng. Mọi thay đổi xuất phát từ ba việc: máy khách boot mạng, đọc nội dung ISO từ network disk của máy chủ, và mở dashboard qua HTTPS.

| Thành phần | SEZOY thay đổi gì | Vì sao | Hoàn tác |
|---|---|---|---|
| **Chứng chỉ HTTPS** | Cài chứng chỉ tự ký của máy vào trust store Windows | Trình duyệt và trình tải ứng dụng tin `https://...:5893` | Xoá khỏi trusted root store (`CN=TekDT Server`) |
| **Helper Wi-Fi** | Thành phần **WinDivert** tuỳ chọn, cài khi bạn đồng ý; chỉ xem gói yêu cầu địa chỉ liên quan boot | Máy khách boot qua Wi-Fi trong khi Windows chia sẻ kết nối | Bộ lọc nhả khi dừng server; xoá ở tab Remove |
| **Firewall** | Thêm rule mang tên SEZOY cho chương trình của nó | Dashboard, tải xuống và màn hình remote nhận kết nối vào | Chỉ chạm rule mang đúng tên SEZOY |
| **Network disk** | Máy khách đọc ISO gốc theo từng phần qua mạng; không có shared folder | Đọc theo nhu cầu, không copy ISO | Kết nối kết thúc khi dừng Boot Server |

- **Chứng chỉ máy chủ:** chứng chỉ HTTPS chỉ thuộc máy chủ này và không thể cấp chứng chỉ cho tên miền khác. Ai giữ file key có thể giả mạo địa chỉ máy chủ, nên bảo vệ như mật khẩu.
- **Sao lưu key:** SEZOY lưu key HTTPS trong vault mã hoá. Sau khi xác nhận có bản sao lưu, bạn có thể xoá bản trên đĩa và SEZOY tự khôi phục khi cần. Ghi đè file key ngoài SEZOY sẽ bị phát hiện và khôi phục từ vault.
- **Linux:** SEZOY không dùng trust store Windows hay WinDivert. Key nằm ở `/opt/sezoy/Keys/`. Bản cài mở các cổng `ufw` SEZOY cần; `45585/UDP` không bao giờ tự mở.
- **Trên máy khách vừa cài:** chứng chỉ máy chủ được tin cho tải ứng dụng, tác vụ một lần tự xoá cài ứng dụng đã chọn, và một helper chờ lệnh điều khiển từ xa. Trong Windows, điều khiển từ xa luôn cần người dùng máy khách đồng ý.
- **SEZOY không bao giờ:** thêm service tự khởi động ngoài máy chủ, sửa ISO gốc khi triển khai bình thường, giải mã lưu lượng, giả mạo máy khác bằng bộ lọc gói, hoặc cấp chứng chỉ cho tên miền khác.
- **Giới hạn đã biết:** gỡ SEZOY chưa tự xoá chứng chỉ khỏi trust store và rule firewall, và file WinDivert chưa tự xoá. Trình duyệt dùng trust store riêng vẫn có thể cảnh báo chứng chỉ. Vault chưa tự sao lưu, nên lên lịch backup. Key dùng thử dùng chung giữa các bản trial; key HTTPS thì không.
- **Kiểm tra nhanh:** **Settings → About → Prepare environment** hiển thị trạng thái chứng chỉ, rule firewall, cổng và helper Wi-Fi theo từng bước.

---

## Sự cố thường gặp

| Triệu chứng | Kiểm tra theo thứ tự |
|---|---|
| Không lên menu boot | Đúng nguồn boot (mục mạng, rút USB thừa); Boot Server chạy trên đúng NIC; ghim phương thức về `auto` sau ba lần lỗi; đổi cổng hoặc thử máy khác |
| Máy vào WinPE nhưng không kết nối | Boot Server truy cập được từ máy khác; cổng firewall mở (Linux mở `45585` tay); máy khách và máy chủ cùng subnet; khởi động lại máy khách sau khi đổi IP máy chủ |
| Không thấy ổ cài | Đã tải gói driver ổ đĩa ở Settings → Drivers; ổ hiện trong firmware với RAID hoặc AHCI khớp; VM đã gắn ổ và controller; nghi phần cứng thì thử ổ khác |
| Secure Boot chặn ISO Linux không chữ ký | Ghi nhận fingerprint kernel một lần qua MOK; ISO có chữ ký boot thẳng; sau cập nhật firmware xoá MOK hint phía máy chủ rồi ghi nhận lại |
| Windows 11 từ chối TPM, RAM hoặc CPU (Microsoft Setup) | Bật nhóm bỏ kiểm tra phần cứng trong preset; chế độ SEZOY bỏ qua các kiểm tra này, nên xem lại preset |
| Kẹt màn hình setup lần đầu | Sửa lỗi validation preset; bật bỏ qua mạng và tài khoản online; ẩn màn hình OEM và Wi-Fi; kiểm quy tắc đặt tên tài khoản |
| Thiếu ứng dụng đã chọn | Máy đích có mạng lúc đăng nhập đầu; app nằm trong preset của máy (tick ở Bước 3 chỉ vào preset mặc định); patch đã thêm; checksum gói custom khớp |
| Điều khiển từ xa đen hoặc mất ngay | Mở lại cửa sổ toàn màn hình cho WinPE; trong Windows người dùng phải đồng ý; sau reboot ở chế độ `once` phải tạo phiên mới; xác nhận máy online |
| Trình duyệt cảnh báo chứng chỉ | Chờ một chu kỳ khởi động lại sau cài lần đầu; cho phép cài vào trust store; đổi địa chỉ máy chủ (chứng chỉ tự tạo sinh lại, key riêng thì không); trình duyệt khác có thể dùng store riêng |
| Máy báo lỗi giữa chừng | Đọc Error Log của máy trước; lấy đuôi log chi tiết qua Get File; sửa đúng một nguyên nhân, thử lại một máy; lỗi phần cứng lặp lại thì chạy HWDiag |

Thêm triệu chứng và cách sửa từng bước ở <https://tekdt.org/docs> mục **Common problems**.

---

## Video hướng dẫn

Mười video ngắn đi qua SEZOY từ cài đặt tới Internet mode. Mỗi video có bản tiếng Anh và bản tiếng Việt trên cùng timeline hình. Phụ đề (`.srt` và `.vtt`) nằm trong `videos/subtitles/` với cùng tên file với video.

| Video | Thời lượng | English | Tiếng Việt |
|---|---|---|---|
| Trailer: một dashboard cho USB, mạng và Internet | 0:56 | [Watch](videos/trailer_en.mp4) | [Xem](videos/trailer_vi.mp4) |
| SEZOY làm gì | 2:11 | [Watch](videos/what-is-sezoy_en.mp4) | [Xem](videos/what-is-sezoy_vi.mp4) |
| Cài đặt và chạy lần đầu | 3:15 | [Watch](videos/install-and-first-run_en.mp4) | [Xem](videos/install-and-first-run_vi.mp4) |
| Mạng, DHCP và Wi-Fi | 3:31 | [Watch](videos/network-settings-and-wifi_en.mp4) | [Xem](videos/network-settings-and-wifi_vi.mp4) |
| Tạo USB và boot qua mạng | 2:45 | [Watch](videos/usb-and-network-boot_en.mp4) | [Xem](videos/usb-and-network-boot_vi.mp4) |
| Profiles, cài tự động và app catalog | 4:09 | [Watch](videos/profiles-and-unattended_en.mp4) | [Xem](videos/profiles-and-unattended_vi.mp4) |
| Theo dõi, log, báo cáo và sao lưu | 3:32 | [Watch](videos/monitor-logs-and-backup_en.mp4) | [Xem](videos/monitor-logs-and-backup_vi.mp4) |
| Internet mode và tài khoản kỹ thuật | 3:04 | [Watch](videos/internet-mode_en.mp4) | [Xem](videos/internet-mode_vi.mp4) |
| Tạo thiết bị boot Internet bằng SEZOY Creator | 2:38 | [Watch](videos/sezoy-creator_en.mp4) | [Xem](videos/sezoy-creator_vi.mp4) |
| Boot qua Internet | 2:12 | [Watch](videos/internet-boot_en.mp4) | [Xem](videos/internet-boot_vi.mp4) |

Bản hướng dẫn đầy đủ (28 phút, tiếng Anh và tiếng Việt) có trên kênh YouTube TekDT: <https://www.youtube.com/@TekDT-org>.

<details>
<summary><strong>Xem trước trailer</strong></summary>

<a href="videos/trailer_vi.mp4"><img src="videos/previews/trailer.gif" alt="Xem trước trailer"></a>

</details>

### Ghi công nhạc nền

Nhạc nền trong video theo giấy phép **Creative Commons Attribution 4.0 International (CC BY 4.0)**: <https://creativecommons.org/licenses/by/4.0/>.

- "Deliberate Thought" của Kevin MacLeod (incompetech.com)
- "Wallpaper" của Kevin MacLeod (incompetech.com)
- "Inspired" của Kevin MacLeod (incompetech.com)

---

## Liên kết

- Tài liệu: <https://tekdt.org/docs>
- Tải về: <https://tekdt.org/download>
- Bản phát hành: <https://github.com/tekdt/sezoybin/releases>
- YouTube: <https://www.youtube.com/@TekDT-org>
- Technician Area: <https://tekdt.org/saas>
- Điều khoản giấy phép: [`LICENSES/`](LICENSES/)
