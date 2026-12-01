# 🖥️ GitHub Actions RDP — Windows Remote Desktop

Spin up a free Windows remote desktop via GitHub Actions and connect through Tailscale VPN.

This repository currently has one active workflow: `RDP` (full). `RDP Lite` is temporarily disabled and kept as `.github/workflows/rdp-lite.yml.disabled`. The Ubuntu, Windows 11, and Termux script files have been removed.

The full workflow is tuned for speed and low lag: it keeps only RDP, Tailscale, Chrome, RAM/disk optimization, and display tweaks.

`main.yml` was rebuilt into 9 focused steps with four dispatch inputs and a job summary card. The unsupported `parallel:` block was removed, `winget` is no longer used on the normal path, Chrome is installed from stable Google MSI URLs (with `winget` only as a last-resort fallback), Tailscale uses its official MSI, and the Tailscale auth key is passed through an environment variable instead of being interpolated into the command line.

## 🚀 Quick Start

### 1. Fork and prerequisites

- Fork this repository, or use it directly if you already own it.
- A Tailscale account (the free tier is enough).
- Install the [Tailscale client](https://tailscale.com/download) on the device you will connect from, and sign in to the **same tailnet**.
- An RDP client: `mstsc` on Windows, Microsoft Remote Desktop on macOS, or any RDP app on iOS/Android.

### 2. Add the Tailscale auth key

1. Open [Tailscale Admin → Auth keys](https://login.tailscale.com/admin/settings/keys).
2. Generate a key with **Reusable** and **Ephemeral** enabled. Add a tag such as `tag:ci` if your tailnet uses tags, and pre-approve it if machine approval is required.
3. Copy the key — Tailscale shows it only once.
4. In your fork, go to **Settings → Secrets and variables → Actions → New repository secret**, name it `TAILSCALE_AUTH_KEY`, and paste the value.

> The workflow reads the key from `env: TS_AUTH_KEY`; it is never written directly into the `tailscale up` command line.

### 3. Run the workflow

1. Open the **Actions** tab and select **RDP** (`main.yml`).
2. Click **Run workflow**. Inputs:
   - `skip_disk_cleanup` (boolean, default `true`) — skip cleanup entirely; uncheck only if `C:` has < 5 GB free.
   - `session_minutes` (`60` / `120` / `240` / `356`, default `356`) — job length; hard cap is 360.
   - `resolution` (`1280x720` or `1920x1080`, default `1920x1080`) — host display cap; match this in your client.
   - `install_chrome` (boolean, default `true`) — disable to skip Chrome install and Edge removal.
3. The run title shows `RDP <session>m / <resolution>` so configurations are easy to tell apart. Open the run's **Summary** tab: the **RDP session** card shows the Tailscale address, username, generated password, resolution, session length, audio service status, and whether the path is `DIRECT` or `RELAY`.
4. A warning annotation is added automatically when Tailscale is relayed via DERP. The same details are still printed in **Connection Info & Keep Alive**.

### 4. Connect

1. Make sure your local device is connected to Tailscale.
2. Open your RDP client and enter the address from the summary or log.
3. Sign in with username `RDP` and the generated password; accept the certificate prompt on first connection.
4. The runner appears on your tailnet as `gh-rdp-<run_id>`.

> ⚠️ Do not use a public IP — the machine is only reachable over **Tailscale VPN**.

The session lasts up to **~5h56m** (GitHub-hosted runner limit). To end it early, open the run and click **Cancel workflow**.

## ⚙️ Workflows & Inputs

| Workflow | File | Runner | Inputs | Default |
|---|---|---|---|---|
| **RDP** | `.github/workflows/main.yml` | `windows-latest` | `skip_disk_cleanup`, `session_minutes`, `resolution`, `install_chrome` | see below |

`RDP Lite` is not listed in Actions because its file extension was changed to `.disabled`; rename it back to `.yml` to re-enable it.

### Timeout

| Workflow | `timeout-minutes` | Approx. |
|---|---|---|
| **RDP** (`main.yml`) | `${{ inputs.session_minutes }}` (`356` by default) | `356` ≈ 5h56m |

GitHub-hosted runners cap a job at **360 minutes (6 hours)**. The default `session_minutes` is `356`; the keep-alive log counts down from the selected value.

### Inputs for `RDP`

| Input | Type | Default | Description |
|---|---|---|---|
| `skip_disk_cleanup` | boolean | `true` | Skip cleanup by default; uncheck to run a minimal temp/cache clean only when `C:` < 5 GB. |
| `session_minutes` | choice | `356` | `60`, `120`, `240`, or `356`; keep under the 360-minute cap. |
| `resolution` | choice | `1920x1080` | `1280x720` or `1920x1080`; host cap, one monitor at 30fps. |
| `install_chrome` | boolean | `true` | Install Chrome and remove Edge; disable to skip both. |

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

## 💾 Disk Cleanup (`RDP`, opt-in only)

By default `skip_disk_cleanup = true`: **nothing is deleted**. Public `windows-latest` VMs normally have ~90 GB free at job start — far more than Tailscale + Chrome need — so the slow cleanup is skipped entirely. `powercfg /h off` still runs in the tuning step.

If you uncheck `skip_disk_cleanup`, the step checks free space first:

| Free space | Action |
|---|---|
| ≥ 5 GB | Skip cleanup and log the measured value — no deletion. |
| < 5 GB | Delete **temp/log/cache folders only** (no DISM `/ResetBase`, no Appx removal). |

This removes the ~45-folder recursive delete and the DISM component-store rebuild that used to make this the slowest step in the workflow.

## 🖥️ RDP Display & Latency

- The runner has a virtual display adapter, so RDP **software-encodes** frames on the CPU. The workflow deliberately avoids forcing AVC444 / hardware H.264 encoding — on a GPU-less VM those policies cause severe input lag.
- By default the host is capped at **1920x1080@30fps, one monitor**, using the progressive codec. Choose `1280x720` via the `resolution` input if input still feels laggy; set the same resolution in your client.
- Both **TCP and UDP 3389** are allowed; RDP prefers UDP for lower, more consistent latency.
- Lower latency: `TcpNoDelay`, `TcpAckFrequency`, network throttling disabled, multimedia/TCP priority.
- Audio redirection is enabled **host-side for every RDP client**: policy overrides are cleared, `UMRDPService` is started, and `AudioEndpointBuilder` / `Audiosrv` are restarted after PlugPlay. Your client still needs playback enabled ("Play on this device/computer") and a reconnect.

## 🔐 Security & Session

- Fixed RDP user `RDP` in `main.yml`.
- Random password: 16 characters (uppercase, lowercase, digits, special characters).
- User added to `Administrators` + `Remote Desktop Users`.
- Firewall opens port 3389; access is via the Tailscale hostname `gh-rdp-<run_id>`.
- Credentials are printed in the Actions log and in the job summary (both visible only to people with repository access).
- `concurrency` keeps one session (`rdp-session`).

## 📁 Repository Structure

```
├── .github/
│   └── workflows/
│       ├── main.yml               # Full RDP (4 inputs, 9 steps, 407 lines)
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

Job timeout is capped at **360 minutes** on GitHub-hosted runners; the workflow selects `356` by default via `session_minutes`.

## 🐢 Troubleshooting slow / laggy RDP

If Task Manager **inside the session shows low CPU and RAM**, the host is not the bottleneck. Look at the network path and the client instead, in this order:

1. **Make sure you ran the updated workflow.** The Actions tab defaults to `main`, which still has the old workflow. Select `feature/new-change` in the branch dropdown, or run `gh workflow run main.yml --ref feature/new-change`.
2. **Check the Tailscale path.** On your local device run `tailscale status` (or `tailscale ping <runner-ip>`). You want `direct <ip>:<port>`. If it shows `relay "xxx"`, traffic is going through a DERP server, which adds a lot of latency even when the host is idle. Try a phone hotspot, allow outbound UDP, or check for a hard NAT. The workflow also prints `tailscale status` in its **Verify RDP** step.
3. **Measure latency and jitter, not bandwidth.** From your device run `ping <tailscale-ip>`: under 50 ms feels local, 100–150 ms is noticeable, over 150 ms or high jitter will feel laggy no matter what Windows settings you change. A steady 200–250 ms can still feel usable — it is `mdev` (jitter) and packet loss that make video and audio stutter. RDP is sensitive to round-trip time, not just Mbps.
4. **Avoid the 56 Kbps trap.** If the client thinks it is on a dial-up link, the host throttles itself while staying idle. In Windows App / `mstsc`, set connection quality to **LAN (10 Mbps or higher)** or leave it on **Detect automatically**. In a saved `.rdp` file check for `connection type:i:6` and `networkautodetect:i:0`.
5. **Check the client, not just the host.** Open Task Manager on your **local** machine during the lag. High local CPU/GPU means client-side decoding is the limit. Test once with classic `mstsc` instead of Windows App to isolate the client. Use one monitor at 1920x1080 and disable "Optimal video quality"/animations.
6. **Confirm UDP is used.** TCP+UDP 3389 are enabled on the host. If your network blocks UDP, RDP falls back to TCP, which is less tolerant of packet loss. If host CPU ever climbs near 100%, drop the client resolution to 1280x720.
7. **Enable free debug logging if needed.** Temporarily set repository variable `ACTIONS_STEP_DEBUG=true` (or `ACTIONS_RUNNER_DEBUG=true` for runner logs), or use **Re-run with debug logging** on an existing run. No secret or paid plan is required; remove the variable afterwards.
8. **No sound?** The host enables redirection and restarts the audio services after PlugPlay; the **Verify RDP** log prints their status. In any RDP client, enable playback on **this device/computer** and reconnect — the setting is negotiated at connect time. Inside the session, `mmsys.cpl` → **Playback** must show **Remote Audio**.
9. **Confirm direct vs relay.** From inside the session run `& "$env:ProgramFiles\Tailscale\tailscale.exe" ping --c 5 <your-phone-tailscale-ip>` (get your phone IP from the Tailscale app). `via DERP (...)` means relayed — switch Wi-Fi/4G or allow outbound UDP 41641. `direct <ip:port>` means the path is fine and the remaining latency is steady distance.
10. **Smooth on another network?** Then the runner is fine and your access link is the bottleneck — compare `mdev` and packet loss, not just average ping. Prefer a wired LAN/Ethernet connection when available — it is usually more stable and faster than Wi-Fi, with less jitter. Otherwise try 5 GHz Wi-Fi, move closer to the router, or allow outbound UDP 41641. Don't assume 4G/5G beats good Wi-Fi: cellular often adds CGNAT and can force a DERP relay — test it with `tailscale ping` before switching. Even audio sounding even on the good network confirms the host-side audio fix is working.

## 💡 Tips

- Install Tailscale on your phone/PC to reach the runner IP.
- Enable drive redirection in your RDP client to copy files back and forth.
- Audio and clipboard redirection are enabled on the host; enable audio playback in your own RDP client and reconnect if you hear nothing.
- Noisy host diagnostics are collapsed in a **Diagnostics** log group; a notice marks the session as ready.
- Stop the session by clicking **Cancel workflow** in the Actions tab.

## ⚠️ Disclaimer

This project is for **educational and personal use only**. Please follow [GitHub's Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and use it responsibly.
