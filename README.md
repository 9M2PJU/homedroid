<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo/homedroid-logo-dark.svg">
  <img src="docs/logo/homedroid-logo-light.svg" alt="Homedroid: turn an old Android phone into a home server" width="540">
</picture>

<h3>Turn an old Android phone into a no-root, always-on home server.</h3>

<p>
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPL--3.0-2563eb?style=for-the-badge"></a>
  <img alt="Version 0.9.4-beta" src="https://img.shields.io/badge/Version-0.9.4--beta-16a34a?style=for-the-badge">
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B%20(API%2029%2B)-3ddc84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="No Root" src="https://img.shields.io/badge/Root-Not%20Required-06b6d4?style=for-the-badge">
</p>

<p>
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Android%20App-7f52ff?style=flat-square&logo=kotlin&logoColor=white">
  <img alt="Go" src="https://img.shields.io/badge/Go-sshd%20%7C%20Caddy%20%7C%20Tailscale-00add8?style=flat-square&logo=go&logoColor=white">
  <img alt="Alpine Linux" src="https://img.shields.io/badge/Alpine-PRoot%20Rootfs-0d597f?style=flat-square&logo=alpinelinux&logoColor=white">
  <img alt="llama.cpp" src="https://img.shields.io/badge/AI-llama.cpp%20%2B%20Vulkan%2FOpenCL-f59e0b?style=flat-square">
  <img alt="MediaCodec" src="https://img.shields.io/badge/Transcoding-MediaCodec%20HW-ef4444?style=flat-square">
</p>

<p>
  <a href="#-highlights">Highlights</a> &nbsp;|&nbsp;
  <a href="#-walkthrough">Walkthrough</a> &nbsp;|&nbsp;
  <a href="#-modules--ports">Modules</a> &nbsp;|&nbsp;
  <a href="#-getting-started">Getting Started</a> &nbsp;|&nbsp;
  <a href="#-feature-tour">Feature Tour</a> &nbsp;|&nbsp;
  <a href="#-architecture">Architecture</a> &nbsp;|&nbsp;
  <a href="#-building-from-source">Build</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/dashboard-overview-dark.png">
  <img src="docs/screenshots/dashboard-overview-light.png" width="860" alt="Homedroid web dashboard showing CPU, temperature, network, battery, memory, storage, and active services">
</picture>

</div>

---

That spare Android phone sitting in a drawer already has an 8-core CPU, a dedicated hardware video encoder, gigabytes of RAM, Wi-Fi, and a battery that acts as a built-in UPS, all while sipping roughly as much power as an LED bulb.

**Homedroid** turns it into a complete, self-hosted home server managed from a sleek web dashboard: media streaming with hardware transcoding, a pocket NAS for USB drives and microSD cards, photo backup, torrent client, web host, network-wide ad blocker, local AI runtime, IPCam, smart-home hub, and multi-phone cluster. **No root, no Termux, and no Linux setup required: just one APK.**

---

## ✨ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 Hardware-Transcoded Media</h3>
      <p>Stream movies and shows with <b>Jellyfin</b>, offloaded to the phone's own <b>MediaCodec</b> hardware encoder so the CPU stays cool. Pair with <b>qBittorrent</b> for sequential downloads straight into your media library.</p>
    </td>
    <td width="50%" valign="top">
      <h3>💾 Pocket NAS (USB &amp; microSD)</h3>
      <p>Plug in a USB OTG drive or microSD card and browse, stream, upload, or download ZIP archives from any browser or over <b>SFTP</b> (<code>/storage/&lt;volume-id&gt;</code>).</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 On-Phone AI (<code>llama.cpp</code>)</h3>
      <p>Run local models (Gemma 4 E2B, Qwen2.5, Llama 3.2, Gemma 3, or any GGUF) on Vulkan/OpenCL GPU or CPU with an <b>OpenAI-compatible API</b> on port <code>8090</code>, cloud fallbacks, and scheduled briefing routines.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🖼️ Immich &amp; Home Assistant</h3>
      <p>Run <b>Immich</b> directly from official OCI container images (including PostgreSQL and Valkey) and <b>Home Assistant</b> without Docker or root access.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌍 Zero-Port-Forwarding Access</h3>
      <p>Built-in <b>Tailscale</b> (no root, no VPN slot) and <b>Cloudflare Tunnel</b> let you reach your server securely from anywhere, even behind CGNAT.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Ad Blocking &amp; Network Tools</h3>
      <p><b>AdGuard Home</b> filters ads across your tailnet or router, while built-in <b>Network Tools</b> provide mDNS/SSDP discovery, ping, traceroute, nmap, iperf3, and speed tests.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🚀 Deploy from GitHub</h3>
      <p>Deploy Node.js, Python, and static sites from Git with automatic project detection, <code>$PORT</code> injection, rollback-safe rebuilds, and 5-minute auto-deploy polling.</p>
    </td>
    <td width="50%" valign="top">
      <h3>📱 Multi-Phone Cluster</h3>
      <p>Pair multiple old phones over <b>mutual TLS</b> (<code>port 8801</code>), manage everything from one sidebar, view all cameras together, and migrate apps with their data between phones.</p>
    </td>
  </tr>
</table>

<div align="center">
  <img src="docs/screenshots/phone-main.png" width="170" alt="Phone app main screen">&nbsp;
  <img src="docs/screenshots/phone-apps.png" width="170" alt="Phone app library">&nbsp;
  <img src="docs/screenshots/phone-storage.png" width="170" alt="Per-app storage selector">&nbsp;
  <img src="docs/screenshots/phone-control-panel.png" width="170" alt="Phone control panel">&nbsp;
  <img src="docs/screenshots/phone-settings.png" width="170" alt="Phone settings">
</div>

---

## 🎥 Walkthrough

<div align="center">
  <img src="docs/walkthrough-preview.gif" width="760" alt="Homedroid walkthrough preview: phone app, web dashboard, SD card files, web terminal, Jellyfin, on-phone AI, GitHub deployments, and phone cluster">
  <p><em>Phone app, web dashboard, external storage, browser terminal, Jellyfin, on-phone AI, GitHub deployments, and multi-phone clustering in action.</em></p>
</div>

---

## 🧩 Modules & Ports

Everything is modular: install or toggle only what you use. Unused services stay completely off.

| Module | What It Does | Default Port |
|---|---|---|
| **Web Dashboard** | Manage services, files, terminal, logs, deployments, and updates from any browser | `8800` |
| **SSH & SFTP** | Public-key-only shell and SFTP server with `ssh -L` port forwarding | `8022` |
| **Web Hosting** | Caddy web server for `~/www` and Git-deployed sites | `8080` |
| **Cloudflare Tunnel** | Publish local services over HTTPS without opening router ports | - |
| **Tailscale** | Private mesh access (`http://homedroid:<port>`), exit node, subnet routes, Serve/Funnel | - |
| **Jellyfin** | Media server with MediaCodec hardware transcoding | `8096` |
| **Immich** | Private photo and video backup running from official OCI images | `2283` |
| **qBittorrent** | Sequential torrent downloads into the shared Media library (`torrent <magnet>` over SSH) | `8081` |
| **Home Assistant** | Smart-home automation hub (network and cloud integrations) | `8123` |
| **AdGuard Home** | Network-wide DNS ad and tracker blocking with blocklists and query logs | `3000` (DNS `1053`) |
| **AI (`llama.cpp`)** | Local LLM chat, OpenAI-compatible API, cloud fallbacks, and scheduled routines | `8090` |
| **IPCam** | Live camera stream, snapshots, video/motion recording, microphone, and TTS announcements | `8800` |
| **Network Tools** | mDNS/SSDP discovery, ping, traceroute, DNS lookup, nmap, HTTP check, whois, iperf3, speed test | `8800` |
| **Wake on LAN** | Wake LAN computers from the dashboard, Tailscale, Cloudflare Tunnel, or `POST /api/wol/wake` | `8800` |
| **Cluster** | Pair multiple Homedroid phones over mutual TLS to manage apps, files, and cameras together | `8801` |

---

## 🚀 Getting Started

1. **Install the APK** from [Releases](https://github.com/xmas-fernandes/homedroid/releases) (or [build from source](#-building-from-source)):
   - `arm64-v8a`: Most 64-bit Android phones from the last ~8 years (required for Immich and on-phone AI).
   - `armeabi-v7a`: Older 32-bit ARM phones.
   - `x86_64`: Emulators and Chromebooks.
   - `universal`: Single APK supporting all ABIs.
2. **Start the server:** Open Homedroid and tap **Start server**. The overview shows your dashboard URL (e.g., `http://192.168.1.20:8800`) and **Dashboard login** reveals the generated password.
3. **Allow background execution:**
   - Open **Settings -> Battery settings -> Allow** (unrestricted battery usage).
   - On Samsung devices, add Homedroid to **Battery -> Background usage limits -> Never sleeping apps**.
   - On Android 12+, disable the phantom process killer (instructions are shown in the app).
4. **Open the dashboard** from any browser on your LAN, or tap **Open control panel** on the phone.
5. **Set up SSH (optional):** Paste your public key (`~/.ssh/id_ed25519.pub`) under **Settings -> SSH public keys**.

```bash
ssh -p 8022 <phone-ip>                      # Phone shell (`alpine` opens a root shell in Alpine Linux)
sftp -P 8022 <phone-ip>                     # File transfer (upload static sites to www/)
ssh -p 8022 <phone-ip> torrent 'magnet:...' # Download sequentially into Media/Downloads
ssh -p 8022 <phone-ip> torrent list         # Check download progress
```

> **Remote Access:** Enable **Tailscale** and open the login link in the dashboard to reach every module at `http://homedroid:<port>`, or paste a **Cloudflare Tunnel** token to publish services over HTTPS with zero port forwarding.
>
> **Battery Care:** Keep the phone in a ventilated spot and, if supported by your device, cap charging at ~80%.

---

## 📸 Feature Tour

### Modules, Pocket NAS & Web Terminal

Open `http://<phone-ip>:8800` from any browser. All dashboard assets are bundled inside the APK and work offline on your local network.

- **Modular Control:** Toggle core services and catalog apps individually with live status, logs, and storage controls.
- **Files:** Browse internal storage, microSD cards, and USB OTG drives; stream media in-browser; upload folders; or download directories as ZIP archives. Over SFTP, external volumes appear under `/storage/<volume-id>`.
- **Terminal:** Built-in `xterm.js` web terminal for both the Android shell and Alpine Linux, with full SSH/terminal session auditing.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/dashboard-modules-dark.png">
    <img src="docs/screenshots/dashboard-modules-light.png" width="820" alt="Homedroid modules page">
  </picture>
  <br><br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/dashboard-files-dark.png">
    <img src="docs/screenshots/dashboard-files-light.png" width="405" alt="Homedroid file browser">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/dashboard-terminal-dark.png">
    <img src="docs/screenshots/dashboard-terminal-light.png" width="405" alt="Homedroid web terminal">
  </picture>
</div>

### Media Streaming (Jellyfin + qBittorrent)

Jellyfin and qBittorrent share a unified `Media` directory. Installing both automatically configures a `Downloads` library in Jellyfin, while qBittorrent downloads pieces sequentially so playback can start immediately. Transcoding is offloaded to Android's MediaCodec hardware encoder.

<div align="center">
  <img src="docs/screenshots/jellyfin.png" width="820" alt="Jellyfin media library running on Android with Homedroid">
</div>

### Deploying from GitHub

Deploy Node.js, Python, or static sites from any Git repository. Homedroid auto-detects the stack, injects `$PORT`, serves static sites via Caddy, keeps the previous build running if a redeploy fails, and optionally polls your branch every 5 minutes for auto-deploy.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/dashboard-deploys-dark.png">
    <img src="docs/screenshots/dashboard-deploys-light.png" width="820" alt="Homedroid GitHub deployments page">
  </picture>
</div>

### On-Phone AI (`llama.cpp` + Routines)

- **Local Inference:** Install Homedroid's ~17 MB Android `llama.cpp` runtime on 64-bit phones, pick from the model catalog (Gemma 4 E2B, Qwen2.5, Llama 3.2, Gemma 3) or load any Hugging Face `.gguf`, and benchmark CPU vs. GPU (Vulkan or Adreno OpenCL). Unstable GPU drivers are automatically detected and avoided.
- **OpenAI-Compatible API:** Connect external apps to `http://<phone-ip>:8090/v1` using `local/<model>` or `<provider>/<model>`.
- **Cloud Fallbacks & Routines:** Configure OpenAI, Gemini, or any OpenAI-compatible endpoint as a fallback, and schedule **Routines** that summarize RSS feeds, web pages, weather, cluster health, and unread IMAP mail into voice announcements, *Briefs*, ntfy, or Telegram alerts.

<div align="center">
  <img src="docs/screenshots/dashboard-ai-dark.png" width="820" alt="Homedroid AI chat running Qwen2.5 locally">
</div>

### Multi-Phone Cluster, IPCam, AdGuard Home & Network Tools

- **Cluster:** Pair multiple phones under **Cluster -> Add a phone** with a 6-digit code over mutual TLS (`port 8801`). Switch phones from the sidebar, move apps with their databases and libraries between phones, copy/move files across phones, and view all cameras on one page.
- **IPCam:** Live video, snapshots, recording, torch toggle, microphone streaming, TTS announcements, and motion-triggered clips (`240p` to `1080p`, `128 MB` to `100 GB` rolling retention).
- **AdGuard Home:** Listens on DNS port `1053`; when **Tailscale** is active, Homedroid forwards port `53` on your tailnet IP to `1053` for whole-tailnet ad blocking.
- **Network Tools & Wake on LAN:** Live interface throughput, mDNS/SSDP discovery, ping, traceroute, DNS lookups, nmap, HTTP checks, whois, iperf3, internet speed tests, and one-click or API-triggered Wake on LAN (`POST /api/wol/wake`).
- **Home-Screen Widget:** Add **Homedroid status** to monitor cluster battery, temperature, and running services directly from your launcher.

<div align="center">
  <img src="docs/screenshots/dashboard-cluster-dark.png" width="820" alt="Homedroid multi-phone cluster dashboard">
</div>

---

## 🏗️ Architecture

Android apps run inside an unprivileged sandbox without root. Homedroid bridges the gap with four core mechanisms:

<div align="center">
  <img src="docs/architecture.svg" width="900" alt="Homedroid system architecture diagram">
</div>

1. **Native Daemons as `lib*.so`:** On Android 10+, apps may only execute binaries unpacked from `nativeLibraryDir`. Homedroid compiles its Go/C daemons (`sshd`, Caddy, `cloudflared`, Tailscale, Android FFmpeg) as `lib*.so` files inside `jniLibs`.
2. **Alpine Linux under PRoot:** Catalog apps and Git deployments run inside a checksum-verified Alpine Linux rootfs (~3 MB) under a patched Termux PRoot, unpacked by [`Tar.kt`](app/src/main/java/dev/homedroid/Tar.kt) and supervised by process group so stopping PRoot never orphans child processes.
3. **OCI Container Runner Without Docker:** [`Oci.kt`](app/src/main/java/dev/homedroid/Oci.kt) pulls multi-arch container images directly from Docker Hub and `ghcr.io`, verifies layer digests, applies whiteouts, converts hard links to copies, and rewrites absolute symlinks so multi-service stacks like **Immich** run cleanly under PRoot.
4. **MediaCodec Transcoding Shim:** Homedroid configures Jellyfin for V4L2 and intercepts `h264_v4l2m2m` calls with a lightweight shim that invokes Android-linked FFmpeg using `h264_mediacodec` (with `/system`, `/apex`, and `/vendor` mounted into Alpine).

<details>
<summary><strong>View all 12 upstream patches in <code>native/patches/</code></strong></summary>

| Patch | Purpose |
|---|---|
| `proot-fork-to-clone` | Rewrite `fork`/`vfork` (used by musl, rejected on x86_64/armv7 Android) to `clone(SIGCHLD)` |
| `proot-sigsys-fork` | Apply the same rewrite inside seccomp SIGSYS handlers (~50x speedup for syscall-heavy workloads) |
| `proot-sigsys-syscall-number` | Fix x86 SIGSYS syscall number register clobbering affecting `rename(2)` and `uv` |
| `proot-sysvipc-memfd` | Back emulated System V shared memory (needed by PostgreSQL) with `memfd` instead of `/dev/ashmem` |
| `proot-netlink-reads` | Allow read-only rtnetlink queries on Android instead of returning empty interface lists |
| `proot-android-default-routes` | Expose Android's per-network policy default routes in the main routing table (needed by libtorrent/DHT) |
| `proot-android-siocgifname` | Answer `SIOCGIFNAME` ioctls from the proot tracer when Android denies them |
| `ffmpeg-mediacodec-extradata-without-eos` | Prevent certain MediaCodec encoders from sticking at EOS during MP4/HLS header probing |
| `ffmpeg-mediacodec-parameter-sets` | Capture Codec2 SPS/PPS parameter sets and repeat them before every key frame |
| `ffmpeg-mediacodec-sync-frames` | Honour forced key frames at HLS segment boundaries via `request-sync` |
| `caddy-cel-v2` | Adapt Caddy CEL expression dependency for Android builds |
| `tailscale-local-port-map` | Map Tailscale local port traffic (including DNS port 53 to AdGuard Home port 1053) |

</details>

---

## 📋 Requirements & Benchmarks

- **OS:** Android 10 (API 29) or newer.
- **CPU:** 64-bit (`arm64-v8a` / `x86_64`) recommended; required for Immich and on-phone `llama.cpp` AI. 32-bit `armeabi-v7a` supports the core server and Alpine apps.
- **Storage:** Varies by app (e.g., Jellyfin ~420 MB + 2 GB free space recommended, Home Assistant ~900 MB, Immich ~1.6 GB).

<details>
<summary><strong>Benchmarks (measured with <code>tools/bench.py</code> on Android 10 x86_64 emulator, 3 GB RAM)</strong></summary>

| Metric | Result |
|---|---|
| Idle RAM (SSH + Web only) | `136 MB` (3 processes) |
| Idle RAM (+ Jellyfin, qBittorrent, Immich) | `1.19 GB` (34 processes; Immich ~800 MB) |
| Idle CPU (SSH + Web only) | `0.1%` of one core |
| Idle CPU (+ Jellyfin, qBittorrent, Immich) | `2.6%` of one core |
| Network throughput (phone -> host, virtual NIC) | `457 MB/s` HTTP, `194 MB/s` SSH |
| Transcoding (1080p -> 720p H.264 via MediaCodec) | `114 fps` (3.8x real time; host software MediaCodec in emulator) |

</details>

---

## 🔐 Security & Limitations

- **Authentication & Rate Limiting:** SSH accepts public keys only. The web dashboard uses a generated password with `HttpOnly`/`SameSite` session cookies (24-hour expiry) and Bearer token support for scripts. Five failed logins trigger a 15-minute cooldown with a shared cross-address budget.
- **Cluster & Secrets:** Cluster pairing uses a 6-digit code verified on both phones and communicates over mutual TLS (`port 8801`). Cloud AI keys and IMAP credentials stay on the phone; database services bind to `localhost` with generated passwords.
- **Security Audits:** [SECURITY-REVIEW-0.8.5.md](docs/SECURITY-REVIEW-0.8.5.md) | [SECURITY-REVIEW-0.9.0.md](docs/SECURITY-REVIEW-0.9.0.md)
- **Known Limitations:** No root means no ports below `1024`, no raw packet capture, and no raw USB/Bluetooth/GPIO device passthrough to Home Assistant. MediaCodec accelerates video encoding while decoding/scaling/burn-in run in software. Immich runs with ML disabled to stay within mobile RAM/thermal budgets.

---

## 🛠️ Building from Source

Prerequisites: **JDK 17+** (JDK 21+ recommended in [CONTRIBUTING.md](CONTRIBUTING.md)), **Go 1.23+**, and the **Android SDK + NDK** (`ANDROID_NDK_HOME` set).

```bash
# Build bundled native binaries (sshd, Caddy, cloudflared, Tailscale, proot, FFmpeg)
native/build-all.sh

# Build release APKs (output in app/build/outputs/apk/release/)
./gradlew assembleRelease

# Or build and run unit tests + lint for debug
./gradlew assembleDebug testDebugUnitTest lintDebug

# Install on a connected device
adb install app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

<details>
<summary><strong>Build notes for individual ABIs, Windows, and release signing</strong></summary>

- Individual native scripts accept ABI arguments (e.g., `native/build-ffmpeg.sh arm64-v8a`).
- On Windows, `tools/dev.ps1` and `tools/build-go-native.ps1` build Go binaries natively; `proot` and `FFmpeg` require Linux or WSL.
- Copy `keystore.properties.example` to `keystore.properties` to sign release APKs with your own key.

</details>

---

## 🤝 Contributing & License

Contributions are welcome! Check [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, adding new apps to [`app/src/main/assets/apps.json`](app/src/main/assets/apps.json), and PR guidelines.

Homedroid is free software licensed under the [GNU General Public License v3.0](LICENSE). Bundled third-party components and their licenses are documented in [THIRD_PARTY.md](THIRD_PARTY.md).
