# 🖥️ GitHub Actions RDP — Windows Remote Desktop

Spin up a free Windows remote desktop via GitHub Actions and connect through Tailscale VPN.

This repository currently has two active workflows: `RDP` (full) and `RDP Lite` (minimal, faster setup). The Ubuntu, Windows 11, and Termux script files have been removed.

## 🚀 Quick Start

1. **Fork** this repository.
2. Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `TAILSCALE_AUTH_KEY` — get it from the [Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys) → Generate auth key (reusable recommended).
3. Open the **Actions** tab and choose:
   - **RDP** (`main.yml`) — full optimization, or
   - **RDP Lite** (`rdp-lite.yml`) — RDP + Tailscale only, faster setup.
4. Click **Run workflow**, set the inputs (see the table below), and run it.
5. Open the **“Connection Info & Keep Alive”** step log to get the IP, username, and password.
6. Install Tailscale on your device, then open **Remote Desktop** (`mstsc`) and enter the Tailscale IP.

> ⚠️ Do not use a public IP — the machine is only reachable over **Tailscale VPN**.

## ⚙️ Workflows & Inputs

| Workflow | File | Runner | Input | Default |
|---|---|---|---|---|
| **RDP** | `.github/workflows/main.yml` | `windows-latest` | `skip_disk_cleanup` | `false` |
| **RDP** | `.github/workflows/main.yml` | `windows-latest` | `install_vulkan` | `true` |
| **RDP Lite** | `.github/workflows/rdp-lite.yml` | `windows-latest` | `username` | `RDP` |

### Timeout

| Workflow | `timeout-minutes` | Approx. |
|---|---|---|
| **RDP** (`main.yml`) | `356` | ~5h56m |
| **RDP Lite** (`rdp-lite.yml`) | `3600` | ~60h (subject to GitHub runner limits) |

The keep-alive timer printed in the Actions log is informational only. The actual session limit is the `timeout-minutes` value configured in each workflow.

### Inputs for `RDP`

| Input | Type | Description |
|---|---|---|
| `skip_disk_cleanup` | boolean | Check this to **skip** the aggressive disk cleanup step. |
| `install_vulkan` | boolean | Install Vulkan Runtime + SwiftShader. Default is `true`. |

### Inputs for `RDP Lite`

| Input | Type | Description |
|---|---|---|
| `username` | string | RDP username to create. Default is `RDP`. The password is still randomly generated (13 characters). |

> The old toggles — `install_vscode`, `install_git`, `install_chrome`, `install_languages`, `install_store`, etc. — are gone. The packages listed below are installed unconditionally by the workflow.

## 📦 Preinstalled (no toggles)

| Group | Contents |
|---|---|
| **Required** | Tailscale VPN, Google Chrome, Microsoft Edge removed |
| **System** | WSL2 + Ubuntu, 7-Zip, Git, Notepad++, WinRAR, DirectX, VC++ Redistributable 2015+ |
| **Languages** | Node.js LTS, Python 3.13, Java JDK 21, .NET 8 Runtime + Desktop Runtime |
| **RDP utilities** | FileZilla, WinSCP, VLC |
| **Store** | Microsoft Store via winget-bootstrap (downloads the latest winget-cli release from GitHub) |
| **Graphics** | Mesa3D at `C:\Mesa3D` (per-app deploy via `perappdeploy.cmd`), Vulkan Runtime + SwiftShader when enabled |

`RDP Lite` does **not** install the list above — it only applies quick optimizations, configures RDP, creates a user, connects Tailscale, and keeps the session alive.

## 🧠 RAM & CPU Optimization (`RDP`)

- High Performance power plan.
- Windows Defender: real-time, archive scan, behavior monitoring, IOAV, script scanning, and MAPS disabled; `WinDefend` / `WdNisSvc` stopped.
- **40 services** disabled (Xbox, Fax, SmartCard, BITS-related, Search, Print Spooler, related Windows Update services, etc.).
- **20 background processes** stopped (SearchIndexer, OneDrive, RuntimeBroker, GameBar, Skype, HxOutlook, etc.).
- Memory compression, prefetch/superfetch, Cortana, notifications, and Game DVR disabled.
- Pagefile set to `1.5x–3x` RAM; `DisablePagingExecutive=1`, `LargeSystemCache=0`.
- Visual effects set to **Best Performance**.

## 💾 Disk Cleanup (`RDP`, unless `skip_disk_cleanup = true`)

| Action | Details |
|---|---|
| Bloat removal | ~45 folders: hosted tool cache, Android SDK, Rust/Go/Java/Python caches, Chocolatey, package cache, MongoDB/MySQL/PostgreSQL, LLVM, temp/log/cache folders, etc. |
| DISM | `/StartComponentCleanup /ResetBase` + `/SPSuperseded` |
| Appx | Remove Xbox, Skype, Maps, Teams, Clipchamp, Bing, Weather/News, legacy Copilot, etc. |
| Finish | `powercfg /h off` + `compact /CompactOS:always` |

The runner usually has around 150 GB total; after cleanup, roughly 80–100 GB is free, depending on the moment.

## 🎮 Graphics & RDP

- **Mesa3D** is fetched from the latest release and extracted to `C:\Mesa3D`; run `perappdeploy.cmd` to apply it per app.
- **Vulkan Runtime + SwiftShader** via `jakoch/install-vulkan-sdk-action@v1` (cached).
- Detects real GPUs (NVIDIA / AMD / Intel Arc-Iris-UHD). If only Hyper-V Video is present, software rendering is used.
- RDP: AVC444, 60fps, H.264, DWM enabled, 4K@60fps, up to 4 monitors, 32-bit color.
- Lower latency: `TcpNoDelay`, `TcpAckFrequency`, network throttling disabled, multimedia/TCP priority.

## 🔐 Security & Session

- Fixed RDP user `RDP` in `main.yml`, or a custom username in `rdp-lite.yml`.
- Random password: 16 characters in `main.yml`, 13 in `rdp-lite.yml` (uppercase, lowercase, digits, special characters).
- User added to `Administrators` + `Remote Desktop Users`.
- Firewall opens port 3389; access is via the Tailscale hostname `gh-rdp-<run_id>` or `gh-lite-<run_id>`.
- Credentials are printed only in the Actions log (visible only to people with repository access).
- `concurrency` keeps one session per workflow (`rdp-session`, `rdp-lite`).

## 📁 Repository Structure

```
├── .github/
│   └── workflows/
│       ├── main.yml       # Full RDP (2 inputs, 468 lines)
│       └── rdp-lite.yml   # Minimal RDP (1 input, 114 lines)
├── AGENTS.md              # Agent/contributor rules
└── README.md
```

## 🔑 Required Secret

| Secret | How to get it |
|---|---|
| `TAILSCALE_AUTH_KEY` | [Tailscale Admin](https://login.tailscale.com/admin/settings/keys) → Generate auth key |

## 🖥️ Runner Specs (reference — `windows-latest`)

| Spec | Value |
|------|-------|
| OS | Windows Server 2025 Datacenter |
| CPU | AMD EPYC 7763 — 2 cores / 4 threads |
| RAM | 16 GB |
| Disk | ~150 GB |
| GPU | Hyper-V Video (virtual) |
| Network | Mellanox ConnectX-4 Lx + Hyper-V adapter |

## 💡 Tips

- Install Tailscale on your phone/PC to reach the runner IP.
- Enable drive redirection in your RDP client to copy files back and forth.
- Audio and clipboard redirection are already enabled.
- Stop the session by clicking **Cancel workflow** in the Actions tab.

## ⚠️ Disclaimer

This project is for **educational and personal use only**. Please follow [GitHub's Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and use it responsibly.
