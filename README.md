<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/homedroid-logo-dark.svg">
    <img src="docs/logo/homedroid-logo-light.svg" alt="Homedroid: turn an old Android phone into a home server" width="520">
  </picture>
</p>

<h1 align="center">Homedroid</h1>

<p align="center">
  <strong>Turn an old Android phone into a no-root home server.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPL--3.0-blue.svg"></a>
  <img alt="Version 0.9.4-beta" src="https://img.shields.io/badge/version-0.9.4--beta-2ea043">
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-3ddc84">
  <img alt="No root required" src="https://img.shields.io/badge/root-not%20needed-00e5ff">
</p>

<p align="center">
  <a href="#modules">Modules</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="#feature-tour">Feature Tour</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#security">Security</a> ·
  <a href="#building-from-source">Building</a> ·
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

---

That spare Android phone in your drawer has an 8-core CPU, a hardware video encoder, gigabytes of RAM, Wi-Fi, and a battery that acts as a built-in UPS, all while drawing roughly as much power as an LED bulb.

**Homedroid** turns it into a self-hosted home server managed from a clean web dashboard: a media server with hardware transcoding, a pocket NAS for USB drives and microSD cards, photo backup, torrent client, web host, network-wide ad blocker, local AI runtime, IPCam, smart-home hub, and multi-phone cluster. **No root, no Termux, and no Linux setup required: just one APK.**

<p align="center">
  <img src="docs/screenshots/dashboard-overview-dark.png" width="820" alt="Homedroid web dashboard showing CPU, temperature, network, battery, memory, storage, and active services">
</p>

## Highlights

- **Media streaming with hardware transcoding:** Run Jellyfin using the phone's own MediaCodec hardware video encoder so the CPU stays cool.
- **Pocket NAS:** Plug in a USB drive (OTG) or microSD card and access files from any browser or over SFTP.
- **On-phone AI:** Run `llama.cpp` locally on the phone's GPU (Vulkan / OpenCL) or CPU, with an OpenAI-compatible API (`port 8090`) and scheduled routines.
- **Private photo backup & smart home:** Run Immich from official container images (including PostgreSQL) and Home Assistant without Docker or root.
- **Zero-port-forwarding remote access:** Built-in Tailscale and Cloudflare Tunnel modules work behind CGNAT.
- **Network-wide ad blocking:** AdGuard Home filters ads and trackers across your tailnet or router.
- **GitHub deployments:** Deploy Node.js, Python, and static sites directly from Git with optional auto-deploy.
- **Multi-phone clustering:** Pair multiple old phones over mutual TLS, view all cameras in one place, and move apps with their data between phones.

<p align="center">
  <img src="docs/screenshots/phone-main.png" width="200" alt="Homedroid Android app main screen">
  <img src="docs/screenshots/phone-apps.png" width="200" alt="Homedroid app library">
  <img src="docs/screenshots/phone-storage.png" width="200" alt="Per-app storage location selector">
  <img src="docs/screenshots/phone-settings.png" width="200" alt="Phone app settings">
</p>

## Modules

Everything in Homedroid is modular: enable or install only what you need. Nothing you do not use runs.

| Module | Description | Default Port |
|---|---|---|
| **Web Dashboard** | Manage services, files, terminal, logs, deployments, and updates from any browser | `8800` |
| **SSH & SFTP** | Public-key-only shell and SFTP server with `ssh -L` port forwarding | `8022` |
| **Web Hosting** | Caddy web server for `~/www` and Git-deployed sites | `8080` |
| **Cloudflare Tunnel** | Expose local services publicly over HTTPS without opening router ports | - |
| **Tailscale** | Private mesh VPN access (`http://homedroid:<port>`), exit node, subnet routes, Serve/Funnel (no root, no VPN slot) | - |
| **Jellyfin** | Media server with MediaCodec hardware transcoding | `8096` |
| **Immich** | Self-hosted photo and video backup running from official OCI container images | `2283` |
| **qBittorrent** | Sequential torrent downloads into the shared Media library; `torrent <magnet>` over SSH | `8081` |
| **Home Assistant** | Smart-home automation hub (network and cloud integrations) | `8123` |
| **AdGuard Home** | Network-wide DNS ad and tracker blocking with blocklists and query logs | `3000` (DNS `1053`) |
| **AI (`llama.cpp`)** | Local LLM chat, OpenAI-compatible API, cloud fallbacks, and scheduled briefing routines | `8090` |
| **IPCam** | Live camera stream, snapshots, video recording, motion clips, microphone, and spoken announcements | `8800` |
| **Network Tools** | Device discovery (mDNS, SSDP/UPnP), ping, traceroute, DNS lookup, nmap, HTTP checks, whois, iperf3, and speed tests | `8800` |
| **Wake on LAN** | Wake LAN machines from the dashboard, Tailscale, Cloudflare Tunnel, or `POST /api/wol/wake` | `8800` |
| **Cluster** | Pair multiple Homedroid phones over mutual TLS to manage apps, files, and cameras from one dashboard | `8801` |

## Getting Started

1. **Install the APK** from [Releases](https://github.com/xmas-fernandes/homedroid/releases) (or [build from source](#building-from-source)):
   - `arm64-v8a`: Most 64-bit Android phones from the last ~8 years (required for Immich and on-phone AI).
   - `armeabi-v7a`: Older 32-bit ARM phones.
   - `x86_64`: Emulators and Chromebooks.
   - `universal`: Larger single APK supporting all ABIs.
2. **Start the server:** Open Homedroid and tap **Start server**. The overview displays the dashboard URL (for example `http://192.168.1.20:8800`) and **Dashboard login** shows the generated password.
3. **Allow background execution:**
   - Open **Settings -> Battery settings -> Allow** (unrestricted battery usage).
   - On Samsung devices, add Homedroid to **Battery -> Background usage limits -> Never sleeping apps**.
   - On Android 12+, disable the phantom process killer (the app provides instructions).
4. **Open the dashboard** from any browser on your network, or tap **Open control panel** on the phone.
5. **Configure SSH (optional):** Paste your public key (`~/.ssh/id_ed25519.pub`) under **Settings -> SSH public keys**.

```bash
ssh -p 8022 <phone-ip>                      # Phone shell (`alpine` opens a root shell in Alpine Linux)
sftp -P 8022 <phone-ip>                     # File transfer (upload static sites to www/)
ssh -p 8022 <phone-ip> torrent 'magnet:...' # Download sequentially into Media/Downloads
ssh -p 8022 <phone-ip> torrent list         # Check download progress
```

6. **Enable remote access (optional):**
   - **Tailscale:** Enable the Tailscale module and open the login link shown in the dashboard to reach every service privately at `http://homedroid:<port>`.
   - **Cloudflare Tunnel:** Create a tunnel in Cloudflare Zero Trust, point a hostname at `http://localhost:<port>`, and paste the tunnel token in the dashboard.

> **Tip:** Keep the phone in a ventilated spot and, if your device supports charge limiting, cap charging around 80% to preserve battery health.

## Feature Tour

### Dashboard, Pocket NAS & Web Terminal

Open `http://<phone-ip>:8800` from any browser. All dashboard assets are bundled inside the app and work offline on your LAN.

- **Files:** Browse internal storage, microSD cards, and USB OTG drives; stream media directly; upload folders; or download directories as ZIP archives. Over SFTP, external volumes are mounted under `/storage/<volume-id>`.
- **Per-app storage:** Choose whether an app stores bulk data inside the app sandbox (no extra permissions) or on internal storage, a microSD card, or a USB drive (`Homedroid/<name>` on Android 11+). Databases and configs remain on internal storage for reliability, and apps pause cleanly if removable media is unplugged.
- **Terminal & SSH logs:** Use the built-in browser terminal (powered by xterm.js) for either the Android shell or Alpine Linux, and inspect every SSH/terminal session and rejected login attempt.

<p align="center">
  <img src="docs/screenshots/dashboard-files-dark.png" width="405" alt="Homedroid file browser">
  <img src="docs/screenshots/dashboard-terminal-dark.png" width="405" alt="Homedroid browser terminal">
</p>

### Media Streaming & Downloads (Jellyfin + qBittorrent)

Jellyfin and qBittorrent share a unified `Media` directory. Installing both automatically adds a `Downloads` library in Jellyfin, while qBittorrent downloads pieces sequentially so playback can start early. Video transcoding is offloaded to the phone's MediaCodec hardware encoder.

<p align="center">
  <img src="docs/screenshots/jellyfin.png" width="820" alt="Jellyfin running on Android with Homedroid">
</p>

### Deploying from GitHub

Deploy Node.js, Python, or static web projects directly from a Git repository. Homedroid detects the project type, lets you configure build/start commands and environment variables (`$PORT` is injected automatically), and serves static sites via Caddy.

- **Redeploy** pulls and rebuilds while keeping the previous version running if a build fails.
- **Auto-deploy** polls the configured branch every 5 minutes without requiring a public webhook.

<p align="center">
  <img src="docs/screenshots/dashboard-deploys-dark.png" width="820" alt="Homedroid GitHub deployments page">
</p>

### On-Phone AI (`llama.cpp` + Routines)

Enable the **AI** module to run models locally on a 64-bit phone or route requests to cloud providers:

- **Local models:** Install Homedroid's Android build of `llama.cpp` (~17 MB) and download catalog models (including Gemma 4 E2B, Qwen2.5, Llama 3.2, and Gemma 3), paste any Hugging Face `.gguf` URL, or upload a model file. Homedroid benchmarks CPU vs. GPU (Vulkan or Qualcomm Adreno OpenCL) and automatically blacklists unstable GPU drivers.
- **OpenAI-compatible API:** Point external apps at `http://<phone-ip>:8090/v1` using `local/<model>` or `<provider>/<model>`.
- **Cloud fallback:** Connect OpenAI, Google Gemini, or any OpenAI-compatible endpoint (OpenRouter, Groq, Ollama, LM Studio) with API keys stored locally on the phone.
- **Routines:** Schedule automated briefs that gather RSS feeds, web pages, weather, phone health, and unread IMAP email (without marking messages read), then deliver summaries via voice announcement, the dashboard *Briefs* view, ntfy, or Telegram.

<p align="center">
  <img src="docs/screenshots/dashboard-ai-dark.png" width="820" alt="Homedroid AI chat running Qwen2.5 locally">
</p>

### IPCam, AdGuard Home, Network Tools & Wake on LAN

- **IPCam:** Grant camera/microphone access once from the phone app to stream live video, capture photos, record clips, toggle the torch, listen to the microphone, or play spoken TTS announcements. Supports continuous motion-triggered recording with configurable resolution (`240p` to `1080p`), frame rate, rotation, motion thresholds, and rolling storage limits (`128 MB` to `100 GB`).
- **AdGuard Home:** Listens on DNS port `1053` (since non-root Android apps cannot bind port `53`). When **Tailscale** is enabled, Homedroid forwards port `53` on the phone's tailnet IP to `1053`, letting you set the phone as a custom nameserver in Tailscale with **Override DNS servers** enabled.
- **Network Tools:** Inspect interfaces, gateways, DNS servers, and live throughput; discover LAN devices via mDNS, SSDP/UPnP, and TCP probes; and run ping, traceroute, DNS lookups, nmap scans, HTTP checks, whois, iperf3 tests, and internet speed tests directly from the dashboard.
- **Wake on LAN:** Save MAC addresses and wake machines from the dashboard, Tailscale, Cloudflare Tunnel, or scripts (`POST /api/wol/wake` with Bearer auth).

### Multi-Phone Cluster & Home-Screen Widget

Pair multiple Android phones under **Cluster -> Add a phone** using a 6-digit verification code. Paired phones communicate over mutual TLS on port `8801`.

- Switch between phones from the top of the sidebar in one unified dashboard.
- View all apps and deployments across phones, and **Move** an app (including settings, database, and optional library) to another phone.
- Monitor every camera on one page and copy/move files between phones.
- Add the **Homedroid status** home-screen widget to monitor cluster health, battery, temperature, and local services at a glance.

<p align="center">
  <img src="docs/screenshots/dashboard-cluster-dark.png" width="820" alt="Homedroid multi-phone cluster dashboard">
</p>

## How It Works

Android apps run in an unprivileged sandbox without root. Homedroid combines several techniques to run a full Linux server stack inside an ordinary APK:

<p align="center">
  <img src="docs/architecture.svg" width="900" alt="Homedroid system architecture diagram">
</p>

### 1. Native Daemons Packaged as Shared Libraries

On Android 10+, apps can only execute binaries unpacked from the APK's native library directory. Homedroid cross-compiles its core daemons (custom Go `sshd`, Caddy, `cloudflared`, Tailscale, and Android FFmpeg) and packages them as `lib*.so` files in `jniLibs` so Android extracts them into an executable directory.

### 2. Alpine Linux Under PRoot

Catalog apps and Git deployments run inside **Alpine Linux** via a patched [Termux PRoot](https://github.com/termux/proot). On first use, Homedroid downloads and checksum-verifies the Alpine rootfs (~3 MB) and unpacks it using a built-in extractor (`Tar.kt`) that handles Android's ownership restrictions. The supervisor manages each service in its own process group so stopping or restarting proot never leaves orphaned child processes.

### 3. OCI Container Images Without Docker

[`Oci.kt`](app/src/main/java/dev/homedroid/Oci.kt) pulls multi-architecture OCI images directly from Docker Hub and `ghcr.io`, verifies layer digests, applies whiteout deletions, converts forbidden hard links into copies, and rewrites absolute symlinks to stay within the rootfs. This allows multi-service stacks like **Immich** (with PostgreSQL and Valkey) to run under PRoot without a Docker daemon.

### 4. Hardware Video Transcoding Shim

Android exposes its hardware video encoder only through **MediaCodec**, not Linux V4L2/VAAPI. Homedroid builds an Android-linked FFmpeg with MediaCodec support and configures Jellyfin to use V4L2 via a lightweight shim. When Jellyfin requests `h264_v4l2m2m`, the shim transparently invokes Android FFmpeg with `h264_mediacodec` (mounting `/system`, `/apex`, and `/vendor` into Alpine), while delegating all other operations to Jellyfin's FFmpeg.

### 5. Upstream Patches (`native/patches/`)

Small, documented patches adapt upstream tools to Android's sandbox:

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

## Requirements

- **OS:** Android 10 (API 29) or newer.
- **CPU:** 64-bit (`arm64-v8a` / `x86_64`) recommended; required for Immich and on-phone `llama.cpp` AI. 32-bit `armeabi-v7a` supports the core server and Alpine apps.
- **Storage:** Varies by selected apps (e.g., Jellyfin ~420 MB + 2 GB recommended free space, Home Assistant ~900 MB, Immich ~1.6 GB).

## Benchmarks

Measured with [`tools/bench.py`](tools/bench.py) over `adb` and SSH on an Android 10 `x86_64` emulator (3 GB RAM):

| Metric | Result |
|---|---|
| Idle RAM (SSH + Web only) | `136 MB` (3 processes) |
| Idle RAM (+ Jellyfin, qBittorrent, Immich) | `1.19 GB` (34 processes; Immich ~800 MB) |
| Idle CPU (SSH + Web only) | `0.1%` of one core |
| Idle CPU (+ Jellyfin, qBittorrent, Immich) | `2.6%` of one core |
| Network throughput (phone -> host, virtual NIC) | `457 MB/s` HTTP, `194 MB/s` SSH |
| Transcoding (1080p -> 720p H.264 via MediaCodec) | `114 fps` (3.8x real time; host software MediaCodec in emulator) |

## Security

- **Authentication:** SSH accepts public keys only. The web dashboard uses a generated password with `HttpOnly`/`SameSite` session cookies (24-hour expiry) and supports Bearer tokens for API automation.
- **Rate limiting:** Five failed dashboard login attempts from an address trigger a 15-minute cooldown with a shared cross-address budget.
- **Cluster & secrets:** Cluster pairing requires manual code confirmation on both phones and communicates over mutual TLS on port `8801`. Cloud AI keys and IMAP credentials remain on the phone; database services bind to `localhost` with generated passwords.
- **Reviews:** See [SECURITY-REVIEW-0.8.5.md](docs/SECURITY-REVIEW-0.8.5.md) and [SECURITY-REVIEW-0.9.0.md](docs/SECURITY-REVIEW-0.9.0.md) for detailed audits.

## Building from Source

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

Individual native build scripts accept target ABIs (e.g., `native/build-ffmpeg.sh arm64-v8a`). On Windows, `tools/dev.ps1` and `tools/build-go-native.ps1` help build Go binaries (proot and FFmpeg builds require Linux or WSL). Copy `keystore.properties.example` to `keystore.properties` to sign release builds with your own key.

## Known Limitations

- **No root:** Cannot bind ports below `1024` (use `8080`, `1053`, Cloudflare Tunnel, or Tailscale) and cannot perform raw packet capture or access raw USB/Bluetooth/GPIO hardware from Alpine/Home Assistant.
- **Hardware transcoding:** Encoding (H.264/HEVC) uses MediaCodec hardware; decoding, scaling, subtitle burn-in, and HDR tone mapping run in software.
- **Immich ML:** Immich runs with machine learning (face recognition / smart search) disabled to stay within phone memory and thermal limits.
- **LAN HTTP:** Local dashboard and app traffic uses HTTP on your LAN; use Tailscale, Cloudflare Tunnel, or `ssh -L` for encrypted remote access.

## Contributing & License

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, adding apps to [`app/src/main/assets/apps.json`](app/src/main/assets/apps.json), and PR guidelines.

Homedroid is licensed under the [GNU General Public License v3.0](LICENSE). Bundled third-party components and their licenses are listed in [THIRD_PARTY.md](THIRD_PARTY.md).
