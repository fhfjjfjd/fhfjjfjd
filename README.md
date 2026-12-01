# 🖥️ GitHub Actions RDP — Windows Remote Desktop

Spin up a free Windows remote desktop via GitHub Actions and connect through Tailscale VPN.

This repository currently has one active workflow: `RDP` (full). `RDP Lite` is temporarily disabled and kept as `.github/workflows/rdp-lite.yml.disabled`. The Ubuntu, Windows 11, and Termux script files have been removed.

The full workflow is tuned for speed and low lag: it keeps only RDP, Tailscale, Chrome, RAM/disk optimization, and display tweaks.

`main.yml` was rebuilt into 9 focused steps. The unsupported `parallel:` block was removed, `winget` is no longer used on the normal path, Chrome is installed from stable Google MSI URLs (with `winget` only as a last-resort fallback), Tailscale uses its official MSI, and the Tailscale auth key is passed through an environment variable instead of being interpolated into the command line.

## 🚀 Quick Start

1. **Fork** this repository.
2. Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `TAILSCALE_AUTH_KEY` — get it from the [Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys) → Generate auth key (reusable recommended).
3. Open the **Actions** tab and choose **RDP** (`main.yml`) — full optimization.
4. Click **Run workflow**, set the input (see the table below), and run it.
5. Open the **“Connection Info & Keep Alive”** step log to get the IP, username, and password.
6. Install Tailscale on your device, then open **Remote Desktop** (`mstsc`) and enter the Tailscale IP.

> ⚠️ Do not use a public IP — the machine is only reachable over **Tailscale VPN**.

## ⚙️ Workflows & Inputs

| Workflow | File | Runner | Input | Default |
|---|---|---|---|---|
| **RDP** | `.github/workflows/main.yml` | `windows-latest` | `skip_disk_cleanup` | `false` |

`RDP Lite` is not listed in Actions because its file extension was changed to `.disabled`; rename it back to `.yml` to re-enable it.

### Timeout

| Workflow | `timeout-minutes` | Approx. |
|---|---|---|
| **RDP** (`main.yml`) | `356` | ~5h56m |

GitHub-hosted runners cap a job at **360 minutes (6 hours)**, so the workflow uses `356` to stay under the limit. The keep-alive log counts down from the same value.

### Inputs for `RDP`

| Input | Type | Description |
|---|---|---|
| `skip_disk_cleanup` | boolean | Check this to **skip** the aggressive disk cleanup step. |

> Minimal by design: only Tailscale and Google Chrome are installed. Tailscale uses its official MSI; Chrome uses two Google-maintained "vanity" URLs that always serve the latest stable MSI. If both Chrome URLs fail, `winget` is tried once, and a failed Chrome install never breaks the RDP session. WSL2, Microsoft Store, Mesa/Vulkan, DirectX/VC++, language runtimes, and extra utilities were removed to cut setup time and background load.

## 📦 Preinstalled (no toggles)

| Group | Contents |
|---|---|
| **Required** | Tailscale VPN (official MSI), Google Chrome (stable MSI URLs, winget fallback), Microsoft Edge removed |
| **Nothing else** | No WSL2, no Store, no graphics runtimes, no language runtimes, no extra apps |

`RDP Lite` is temporarily disabled to focus development on the full workflow. Its file is preserved as `.github/workflows/rdp-lite.yml.disabled` and can be re-enabled by renaming it back to `.yml`.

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
| Finish | `powercfg /h off` (CompactOS was dropped to avoid runtime CPU overhead) |

GitHub-hosted Windows runners provide a **14 GB SSD**; cleanup reclaims several GB. Use `skip_disk_cleanup` only when a faster start matters more than free space.

## 🖥️ RDP Display & Latency

- Detects real GPUs (NVIDIA / AMD / Intel Arc-Iris-UHD); a virtual Hyper-V Video adapter is reported as software rendering.
- RDP: AVC444, 60fps, H.264, DWM enabled, 4K@60fps, up to 4 monitors, 32-bit color.
- Lower latency: `TcpNoDelay`, `TcpAckFrequency`, network throttling disabled, multimedia/TCP priority.

## 🔐 Security & Session

- Fixed RDP user `RDP` in `main.yml`.
- Random password: 16 characters (uppercase, lowercase, digits, special characters).
- User added to `Administrators` + `Remote Desktop Users`.
- Firewall opens port 3389; access is via the Tailscale hostname `gh-rdp-<run_id>`.
- Credentials are printed only in the Actions log (visible only to people with repository access).
- `concurrency` keeps one session (`rdp-session`).

## 📁 Repository Structure

```
├── .github/
│   └── workflows/
│       ├── main.yml               # Full RDP (1 input, 9 steps, 346 lines)
│       └── rdp-lite.yml.disabled  # Minimal RDP — temporarily disabled
└── README.md
```

## 🔑 Required Secret

| Secret | How to get it |
|---|---|
| `TAILSCALE_AUTH_KEY` | [Tailscale Admin](https://login.tailscale.com/admin/settings/keys) → Generate auth key. Prefer **ephemeral**, **reusable**, **tagged**, and pre-approved for short-lived runners. |

The key is exposed only through `env: TS_AUTH_KEY`; it is not written into the `tailscale up` command line.

## 🖥️ Runner Specs (`windows-latest`, per GitHub docs 2026)

| Spec | Public repo | Private repo |
|------|-------------|--------------|
| OS | Windows Server 2025 | Windows Server 2025 |
| CPU | 4 vCPU | 2 vCPU |
| RAM | 16 GB | 8 GB |
| Storage | 14 GB SSD | 14 GB SSD |
| GPU | Hyper-V Video (virtual) | Hyper-V Video (virtual) |
| Network | Mellanox ConnectX-4 Lx + Hyper-V adapter | Mellanox ConnectX-4 Lx + Hyper-V adapter |

Job timeout is capped at **360 minutes** on GitHub-hosted runners; the workflow uses `356`.

## 💡 Tips

- Install Tailscale on your phone/PC to reach the runner IP.
- Enable drive redirection in your RDP client to copy files back and forth.
- Audio and clipboard redirection are already enabled.
- Stop the session by clicking **Cancel workflow** in the Actions tab.

## ⚠️ Disclaimer

This project is for **educational and personal use only**. Please follow [GitHub's Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and use it responsibly.
