# 🖥️ GitHub Actions RDP — Windows Remote Desktop

Tạo máy tính Windows từ xa miễn phí qua GitHub Actions, kết nối qua Tailscale VPN.

Repo hiện có **2 workflow còn hoạt động**: `RDP` (đầy đủ) và `RDP Lite` (tối giản, nhanh). Các workflow Ubuntu, Windows 11 và các script Termux đã được gỡ bỏ.

## 🚀 Quick Start

1. **Fork** repo này.
2. Vào **Settings → Secrets and variables → Actions → New repository secret**, thêm:
   - `TAILSCALE_AUTH_KEY` — lấy tại [Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys) → Generate auth key (nên chọn **reusable**).
3. Vào tab **Actions**, chọn:
   - **RDP** (`main.yml`) — đầy đủ tối ưu, hoặc
   - **RDP Lite** (`rdp-lite.yml`) — chỉ RDP + Tailscale, cài nhanh hơn.
4. Bấm **Run workflow**, chọn input (xem bảng bên dưới) rồi chạy.
5. Mở log bước **“Connection Info & Keep Alive”** để lấy IP, username và password.
6. Cài Tailscale trên thiết bị của bạn, rồi mở **Remote Desktop** (`mstsc`) và nhập địa chỉ IP Tailscale ở trên.

> ⚠️ Không dùng IP public — máy chỉ reachable qua **Tailscale VPN**.

## ⚙️ Workflows & Inputs

| Workflow | File | Runner | Input | Default |
|---|---|---|---|---|
| **RDP** | `.github/workflows/main.yml` | `windows-latest` | `skip_disk_cleanup` | `false` |
| **RDP** | `.github/workflows/main.yml` | `windows-latest` | `install_vulkan` | `true` |
| **RDP Lite** | `.github/workflows/rdp-lite.yml` | `windows-latest` | `username` | `RDP` |

### Input của `RDP`

| Input | Type | Mô tả |
|---|---|---|
| `skip_disk_cleanup` | boolean | Tick để **bỏ qua** bước dọn đĩa aggressive. |
| `install_vulkan` | boolean | Cài Vulkan Runtime + SwiftShader. Mặc định `true`. |

### Input của `RDP Lite`

| Input | Type | Mô tả |
|---|---|---|
| `username` | string | Tên user RDP được tạo. Mặc định `RDP`. Password vẫn được random 13 ký tự. |

> Không còn các toggle `install_vscode`, `install_git`, `install_chrome`, `install_languages`, `install_store`... như phiên bản cũ. Các phần mềm dưới đây được cài **cố định** trong workflow.

## 📦 Cài đặt sẵn (không cần toggle)

| Nhóm | Nội dung |
|---|---|
| **Bắt buộc** | Tailscale VPN, Google Chrome, gỡ Microsoft Edge |
| **Hệ thống** | WSL2 + Ubuntu, 7-Zip, Git, Notepad++, WinRAR, DirectX, VC++ Redistributable 2015+ |
| **Ngôn ngữ** | Node.js LTS, Python 3.13, Java JDK 21, .NET 8 Runtime + Desktop Runtime |
| **Tiện ích RDP** | FileZilla, WinSCP, VLC |
| **Store** | Microsoft Store qua winget-bootstrap (tải bản winget-cli mới nhất từ GitHub) |
| **Đồ họa** | Mesa3D tại `C:\Mesa3D` (deploy per-app qua `perappdeploy.cmd`), Vulkan Runtime + SwiftShader (nếu bật) |

`RDP Lite` **không** cài danh sách trên — nó chỉ làm: tối ưu nhanh, cấu hình RDP, tạo user, kết nối Tailscale, giữ phiên.

## 🧠 Tối ưu RAM & CPU (`RDP`)

- Power plan **High Performance**.
- Windows Defender: tắt real-time, archive scan, behavior monitoring, IOAV, script scanning, MAPS; dừng `WinDefend` / `WdNisSvc`.
- Vô hiệu hóa **40 dịch vụ** (Xbox, Fax, SmartCard, BITS-like, Search, Print Spooler, Windows Update liên quan, v.v.).
- Dừng **20 tiến trình** nền (SearchIndexer, OneDrive, RuntimeBroker, GameBar, Skype, HxOutlook, v.v.).
- Tắt memory compression, prefetch/superfetch, Cortana, notifications, Game DVR.
- Pagefile tự chỉnh `1.5x–3x` RAM; `DisablePagingExecutive=1`, `LargeSystemCache=0`.
- Visual effects để ở chế độ **Best Performance**.

## 💾 Dọn đĩa (`RDP`, trừ khi `skip_disk_cleanup = true`)

| Việc làm | Chi tiết |
|---|---|
| Xóa bloat | ~45 thư mục: hosted tool cache, Android SDK, Rust/Go/Java/Python cache, Chocolatey, package cache, MongoDB/MySQL/PostgreSQL, LLVM, temp/log/cache... |
| DISM | `/StartComponentCleanup /ResetBase` + `/SPSuperseded` |
| Appx | Gỡ Xbox, Skype, Maps, Teams, Clipchamp, Bing, Weather/News, Copilot cũ... |
| Kết thúc | `powercfg /h off` + `compact /CompactOS:always` |

Máy runner thường có ~150 GB, sau dọn còn khoảng 80–100 GB trống (tùy thời điểm).

## 🎮 Đồ họa & RDP

- **Mesa3D** tải từ bản release mới nhất và giải nén vào `C:\Mesa3D`; dùng `perappdeploy.cmd` nếu muốn apply cho từng app.
- **Vulkan Runtime + SwiftShader** qua `jakoch/install-vulkan-sdk-action@v1` (có cache).
- Tự nhận diện GPU thật (NVIDIA / AMD / Intel Arc-Iris-UHD). Nếu chỉ có Hyper-V Video → dùng software rendering.
- RDP: AVC444, 60fps, H.264, DWM bật, 4K@60fps, tối đa 4 màn hình, 32-bit color.
- Giảm độ trễ: `TcpNoDelay`, `TcpAckFrequency`, tắt network throttling, ưu tiên multimedia/TCP.

## 🔐 Bảo mật & Phiên

- User RDP cố định `RDP` (`main.yml`) hoặc do bạn đặt (`rdp-lite.yml`).
- Password random: `main.yml` 16 ký tự, `rdp-lite.yml` 13 ký tự (chữ hoa, thường, số, ký tự đặc biệt).
- User được thêm vào `Administrators` + `Remote Desktop Users`.
- Firewall chỉ mở port 3389; truy cập qua hostname Tailscale dạng `gh-rdp-<run_id>` hoặc `gh-lite-<run_id>`.
- Thông tin đăng nhập chỉ in trong log Actions (người có quyền repo mới xem được).
- `concurrency` giúp chỉ giữ 1 phiên cho mỗi workflow (`rdp-session`, `rdp-lite`).

> 📝 `main.yml` có `timeout-minutes: 356` (~5h56m) nhưng dòng log keep-alive vẫn tính theo 3600 phút. Con số trong log chỉ để theo dõi; thời gian kết thúc thực tế do cấu hình job/GitHub quyết định.

## 📁 Cấu trúc repo

```
├── .github/
│   └── workflows/
│       ├── main.yml       # RDP đầy đủ (2 inputs, 468 dòng)
│       └── rdp-lite.yml   # RDP tối giản (1 input, 114 dòng)
└── README.md
```

## 🔑 Secret bắt buộc

| Secret | Cách lấy |
|---|---|
| `TAILSCALE_AUTH_KEY` | [Tailscale Admin](https://login.tailscale.com/admin/settings/keys) → Generate auth key |

## 🖥️ Runner specs (tham khảo — `windows-latest`)

| Spec | Giá trị |
|------|--------|
| OS | Windows Server 2025 Datacenter |
| CPU | AMD EPYC 7763 — 2 cores / 4 threads |
| RAM | 16 GB |
| Disk | ~150 GB |
| GPU | Hyper-V Video (virtual) |
| Network | Mellanox ConnectX-4 Lx + Hyper-V adapter |

## 💡 Tips

- Cài Tailscale trên điện thoại/PC của bạn để truy cập IP của runner.
- Bật drive redirection trong RDP client để copy file qua lại.
- Audio và clipboard redirection đã được bật.
- Dừng phiên bằng cách **Cancel workflow** trong tab Actions.

## ⚠️ Disclaimer

Dự án chỉ dùng cho mục đích **học tập và cá nhân**. Vui lòng tuân thủ [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) và dùng có trách nhiệm.
