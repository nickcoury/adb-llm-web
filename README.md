# adb-llm-web

Connect an Android phone to a Linux container running ADB and an LLM CLI via WebUSB.

**Status:** Research & Planning

## The Vision

Use a website to connect your Android phone via WebUSB, then run an LLM (via OpenCode CLI or similar) in a lightweight Linux environment to execute tasks on the phone -- debloating, rooting, loading ROMs, installing apps, setting up Termux and servers, etc.

Inspired by [printervention.app](https://printervention.app/details) which uses WebUSB + v86 (x86 emulator in WASM) + Alpine Linux to drive old Canon SELPHY printers from a browser.

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for full technical analysis, architecture options, and research findings.

### Reference Architecture (printervention.app)

printervention.app connects a browser to an old Canon photo printer via WebUSB. The architecture:
- **Browser**: WebUSB API connects to printer, sends print commands
- **v86**: x86 CPU emulator running in WASM, boots Alpine Linux with CUPS + Gutenprint drivers
- **USB/IP + tcpip.js**: Bridges emulated Linux USB to real WebUSB
- **Result**: Complete Linux VM with printer drivers, running in a browser tab

Can we do the same for Android phones?

### Architecture Options Explored

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **A: Browser WASM VM → Phone** | v86 or similar running Alpine Linux + ADB + LLM CLI, connected to phone via WebUSB | No phone-side install, works from any browser | WebUSB Android support limited, ADB protocol complex, WASM VM slow |
| **B: Termux on Phone** | Install Termux on phone, expose shell via SSH/HTTP, connect from browser via Cloudflare Tunnel | Full Linux environment on phone, well-tested | Requires Termux install on phone, SSH/HTTP bridge complexity |
| **C: Lightweight WASM ADB Client** | Pure JS ADB client (adbkit/adb.js) via WebUSB, LLM CLI in cloud | Browser-only UI, no phone install | WebUSB Android limitations, Chrome only |
| **D: Hybrid** | Minimal companion app on phone + browser-based UI + cloud LLM | Best of both worlds | More complexity, companion app required |

### Recommended Architecture

**Option B (Termux + Cloudflare) is the most feasible for real Android phones today.**

1. User installs Termux on Android
2. Termux runs an SSH server or HTTP API
3. Browser connects via Cloudflare Tunnel (avoids port forwarding)
4. LLM CLI runs either:
   - On a cloud server (recommended for power/compatibility)
   - Inside Termux on the phone (limited by phone hardware)
5. ADB commands forwarded through the tunnel to phone

For GitHub Pages: The site is a static frontend. It connects via Cloudflare Tunnel to a lightweight backend that bridges to the phone.

## Key Research Findings

- **WebUSB + Android**: Works in Chrome for USB device access. Android must have USB debugging enabled. Not all Android devices expose ADB over USB in a way WebUSB can use.
- **v86 WASM VM**: Can run x86 Linux in browser. ~50MB WASM binaries. Slower but functional. Not practical for ARM Android phones directly.
- **adbkit / adb.js**: Pure JS ADB protocol implementations exist. Could enable browser-based ADB commands.
- **Termux**: Best Linux environment on Android. Python, Go, Node all available. Can run SSH server, HTTP API servers.
- **Cloudflare Workers**: Can proxy ADB over HTTP but ADB protocol is binary/stateful -- complex translation needed.
- **GitHub Pages**: Static files only. WebSocket requires separate service (Cloudflare Durable Objects, or external service like Pusher/Ably).

## What This Repo Will Build

1. **Frontend** (GitHub Pages): Browser-based UI for device connection, command input, output display
2. **Backend bridge** (Cloudflare Workers/Functions or lightweight VPS): Tunnel proxy, LLM CLI execution
3. **Phone companion** (Termux scripts): SSH/HTTP server setup automation

## Testing Strategy

### Phase 1: Local ADB
- Connect Android phone to Linux desktop via USB
- Run `adb devices` to verify connection
- Test WebUSB API from Chrome DevTools
- Verify adbkit/adb.js can communicate

### Phase 2: Browser ADB
- Implement minimal WebUSB → ADB bridge
- Test basic commands: `adb shell ls`, `adb shell pm list packages`
- Verify binary protocol handling

### Phase 3: LLM Integration
- Deploy OpenCode CLI (or litellm proxy) to cloud server
- Connect ADB session to LLM CLI
- Test natural language commands: "list my installed apps", "uninstall bloatware"

### Phase 4: Deployment
- GitHub Pages frontend
- Cloudflare Worker or lightweight VPS backend
- Automated Termux setup script

## References

- [printervention.app](https://printervention.app/details) -- the inspiration
- [v86](https://github.com/copy/v86) -- x86 emulator in WASM
- [adbkit](https://github.com/DeviceFarmer/adbkit) -- Node.js ADB client
- [adb.js](https://github.com/adbjs/adb.js) -- Pure JS ADB implementation
- [Termux](https://termux.com/) -- Linux environment on Android
- [WebUSB API](https://developer.mozilla.org/en-US/docs/Web/API/WebUSB_API)
- [USB/IP Project](https://usbip.sourceforge.net/) -- USB over IP
- [Cloudflare Workers](https://workers.cloudflare.com/) -- Serverless edge functions
- [litellm](https://github.com/BerriAI/litellm) -- Unified LLM API proxy
