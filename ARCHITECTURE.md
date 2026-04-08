# Architecture Research & Plan

## Table of Contents
1. [printervention.app Analysis](#printerventionapp-analysis)
2. [WebUSB + Android ADB Feasibility](#webusb--android-adb-feasibility)
3. [Architecture Options](#architecture-options)
4. [LLM CLI Integration](#llm-cli-integration)
5. [Security Model](#security-model)
6. [GitHub Pages Constraints](#github-pages-constraints)
7. [Testing Plan](#testing-plan)

---

## printervention.app Analysis

**What it does**: Lets any browser connect to old Canon SELPHY photo printers via WebUSB, boot a complete Alpine Linux VM in WASM (using v86), run CUPS + Gutenprint drivers inside the VM, and print photos through the emulated Linux environment bridged to real WebUSB.

**Key architectural innovations**:
1. **v86 WASM VM**: Emulates x86 CPU + full machine in browser. Compiles machine code to WASM at runtime. Boots Alpine Linux.
2. **WebUSB bridge**: Browser connects to printer via WebUSB API. Data flows through the emulated Linux VM's USB subsystem.
3. **USB/IP + tcpip.js**: Bidirectional bridge between emulated Linux USB and real WebUSB. This was the breakthrough -- without this, data only flowed one way.
4. **CUPS as printer driver layer**: Standard Linux print spooler thinks it's talking to local USB. CUPS backend script forwards data to browser via v86 TTY.

**Key lesson**: The browser runs a full Linux VM with real drivers. The phone's role is just USB device -- it doesn't need any special software.

---

## WebUSB + Android ADB Feasibility

### What is WebUSB?
WebUSB is a browser API that lets web pages communicate directly with USB devices. Chrome/Edge only (no Firefox/Safari). Requires user to grant device permission.

### Can WebUSB talk to an Android phone in USB debugging mode?
**Yes, but with caveats**:

1. **Chrome on desktop**: When you plug an Android phone with USB debugging enabled into a desktop Chrome, the phone appears as a USB device. WebUSB can enumerate it. However, ADB daemon on the phone uses a custom protocol -- you'd need to implement ADB in JavaScript.

2. **adbkit / adb.js exist**: There are pure JavaScript ADB protocol implementations:
   - [adbkit](https://github.com/DeviceFarmer/adbkit) -- Most mature Node.js ADB client
   - [adb.js](https://github.com/adbjs/adb.js) -- Pure JS ADB implementation with TypeScript support

3. **The hard part**: WebUSB exposes raw USB. ADB is a custom protocol layered on USB. You need to implement the ADB handshake (auth token, RSA key exchange) in JS.

4. **Mobile Chrome**: WebUSB works on Chrome for Android but has additional restrictions. A website cannot automatically connect to your phone -- user must grant permission each session.

5. **Chrome Extension alternative**: [WebUSB-for-Chrome-Extensions](https://github.com/google/chrome-extensions-samples/tree/main/experimental/webusb) enables WebUSB for extensions with fewer restrictions.

### What about WASM running a Linux container?
**v86 emulates x86, not ARM**. Android phones are ARM. You can't run the phone's OS in v86.

**However**, for the *server* side (running the LLM CLI), you could use:
- v86 or [jslite](https://github.com/sergey48k/jslite) to run a lightweight x86 Linux in the browser
- [WASM containers](https://wasmer.io/) like Wasmer or Wasmtime for running Linux binaries in WASM
- [Docker+WASM](https://www.docker.com/blog/docker-wasmer-integration/) integration

**Practical limit**: Running a full LLM CLI (like OpenCode) in WASM in a browser is technically possible but would be large (~hundreds of MB for the WASM binary) and slow.

### Termux approach (most practical for phone-side)
Termux on Android provides:
- Full Linux environment ( Alpine-style)
- Package manager (pkg)
- Python, Go, Node.js, Rust available
- Can run SSH server (`pkg install openssh`)
- Can run HTTP API servers
- Can compile/run ARM binaries

**User flow**:
1. Install Termux from F-Droid (Google Play version is deprecated)
2. Run setup script from website (copies SSH keys, starts server)
3. Browser connects via Cloudflare Tunnel (no port forwarding needed)

---

## Architecture Options

### Option A: Browser WASM VM + WebUSB ADB (v86 path)

```
Browser Tab
├── v86 WASM VM (Alpine Linux + ADB + LLM CLI)
│   ├── ADB server running in VM
│   └── OpenCode CLI running in VM
└── WebUSB → Android Phone USB
    └── Android USB debugging mode
```

**Pros**:
- No phone-side install required
- Works from any Chrome browser
- Complete control over environment

**Cons**:
- v86 is x86, phone is ARM -- can't emulate phone's OS
- WebUSB Android support is limited to Chrome desktop
- ADB protocol implementation in JS is complex
- WASM LLM CLI would be large/slow
- No natural way to run ARM binaries on x86 VM

**Verdict**: ❌ Not practical. Wrong architecture direction.

---

### Option B: Termux on Phone + Browser UI + Cloud LLM (Recommended)

```
Browser (GitHub Pages)
└── WebSocket/HTTP → Cloudflare Worker/Tunnel
    └── Cloud Server (LLM CLI + ADB Forwarding)
        └── Cloudflare Tunnel (no open ports)
            └── Termux on Android Phone
                ├── ADB daemon (or SSH)
                └── Termux environment
```

**Pros**:
- Real, full Linux on the phone
- Termux is well-maintained, many packages
- No complex protocol translation needed
- LLM runs on capable cloud hardware
- Can handle all Android operations

**Cons**:
- Requires Termux installation on phone
- User needs to run setup script
- Cloudflare Tunnel requires Cloudflare account

**Verdict**: ✅ Most feasible for real-world Android phone management.

---

### Option C: Browser JS ADB Client + Cloud LLM

```
Browser (GitHub Pages)
├── adbkit/adb.js (pure JS ADB)
│   └── WebUSB → Android Phone
└── WebSocket → Cloud LLM CLI
```

**Pros**:
- No phone-side install (if WebUSB works)
- Direct ADB from browser
- Minimal infrastructure

**Cons**:
- WebUSB Android support is unreliable
- Chrome extension likely needed for full ADB access
- ADB auth/RSA handshake is complex in JS
- Mobile Chrome WebUSB support is limited

**Verdict**: ⚠️ Viable for desktop Chrome only. Not reliable for general use.

---

### Option D: Hybrid -- Minimal APK + Browser UI

```
Browser (GitHub Pages)
└── WebSocket/HTTP → Lightweight VPS
    └── LLM CLI
        └── ADB (over network to phone's companion APK)
            └── Companion APK on Android
                └── Local ADB daemon
```

**Pros**:
- Works across all browsers
- Phone companion app handles ADB
- LLM on capable server
- No port forwarding needed (phone connects out)

**Cons**:
- Requires companion APK installation
- Custom development needed
- APK signing/distribution complexity

**Verdict**: ⚠️ Good middle ground but requires custom APK development.

---

## LLM CLI Integration

### OpenCode CLI (sst/opencode)
- Node.js based CLI tool
- Designed for AI-assisted coding
- **Android/ARM**: Not a primary target, no official ARM builds
- **Can run in Termux**: Node.js available via pkg
- **Server mode**: Likely interactive only

### litellm
- Python-based unified LLM API proxy
- **Android/ARM**: ✅ Works in Termux (Python native)
- **Server mode**: ✅ Excellent proxy mode (`litellm --proxy`)
- **Providers**: 100+ (OpenAI, Anthropic, Azure, AWS Bedrock, etc.)
- **Verdict**: ✅ Best for Termux + cloud hybrid

### go-cody
- Go-based CLI (related to SourceGraph Cody)
- **Android/ARM**: ✅ Cross-compiles easily (`GOOS=linux GOARCH=arm64`)
- **Server mode**: Likely yes
- **Verdict**: ✅ Good for native ARM binary on phone

### ollama
- Local LLM runtime (all inference on-device)
- **Android/ARM**: ✅ ARM64 builds available
- **Server mode**: ✅ Excellent (`ollama serve`)
- **Providers**: Local models only (Llama, Mistral, etc.)
- **Verdict**: ✅ Best if you want everything on the phone (no cloud)

### Recommendation
- **For cloud-powered**: litellm proxy on a VPS + Termux SSH connection
- **For phone-powered**: ollama server in Termux + SSH connection
- **For flexibility**: go-cody cross-compiled to ARM binary

---

## Security Model

### WebUSB Permissions
- User must explicitly grant device access per-session
- Permission persists only for current origin
- Chrome shows permission dialog when site requests device

### Browser-to-Phone Trust
- USB debugging requires user to accept RSA key prompt on phone
- Each computer needs approval (user must confirm on phone)
- Revoke via `adb revoke <package>` or phone settings

### Network Bridge Security
- Cloudflare Tunnel: Encrypted, authenticated
- SSH: Key-based auth only recommended
- LLM API: Use API keys, never expose credentials

### Browser Origin Security
- GitHub Pages origin: `nickcoury.github.io`
- WebUSB API only works on secure contexts (HTTPS)
- CSP headers can restrict external connections

---

## GitHub Pages Constraints

**What GitHub Pages provides**:
- Static file hosting (HTML, CSS, JS, images, WASM)
- HTTPS by default
- Custom domain support
- No server-side code execution
- No WebSocket server hosting
- No persistent connections (unless via external service)

**Implications for this project**:

1. **Frontend is fine**: The browser UI, JavaScript, and any WASM can all be served from GitHub Pages.

2. **Backend required**: You need something to:
   - Bridge browser WebSocket to phone SSH/ADB
   - Run the LLM CLI
   - Handle persistent connections

3. **Options for the backend**:
   - **Cloudflare Workers + Durable Objects**: WebSocket support, ADB proxy possible but complex
   - **Cloudflare Tunnel**: Expose a local SSH/ADB service to the browser
   - **Lightweight VPS**: Simple SSH/WebSocket server, $5-10/month
   - **Render.com or Railway**: Free tier available, easy deployments

4. **Recommended**: Use GitHub Pages for frontend + Cloudflare Tunnel连接到托管在便宜的VPS上的后端服务。或者使用 Cloudflare Workers 作为桥接层。

---

## Testing Plan

### Phase 1: Local ADB Verification
**Goal**: Verify Android phone connects via USB to Linux desktop

```
1. Enable USB debugging on Android (Developer options)
2. Connect phone to Linux desktop via USB
3. Run: adb devices (should show device)
4. Test basic commands:
   - adb shell ls /sdcard
   - adb shell pm list packages
   - adb shell getprop ro.build.version.release
5. Verify: Can we enumerate these from JavaScript in Chrome DevTools?
```

**Success criteria**: Phone responds to ADB commands from desktop.

### Phase 2: WebUSB API Exploration
**Goal**: Understand WebUSB capabilities and limitations with Android

```
1. Open Chrome DevTools → navigate to any page
2. In console:
   navigator.usb.getDevices()
   → Does it show the Android device?
3. Try: const device = await navigator.usb.requestDevice({filters: []})
4. Check: What endpoints are available?
5. Document: Which Android devices expose what over USB
```

**Success criteria**: Understand what's possible with WebUSB + Android.

### Phase 3: Minimal ADB JS Implementation
**Goal**: Get basic ADB working from browser JavaScript

```
1. Set up minimal HTML page with adbkit or adb.js
2. Try WebUSB connection to phone
3. Implement: adb devices equivalent
4. Implement: adb shell ls
5. Debug: Where does it fail?
```

**Success criteria**: Basic ADB commands work from browser.

### Phase 4: LLM CLI Integration
**Goal**: Connect LLM CLI to ADB session

```
1. Deploy litellm proxy to cloud server
2. Set up Cloudflare Tunnel to phone's Termux
3. Connect browser → cloud LLM → phone
4. Test: "list my installed apps" → natural language command
5. Test: "uninstall Facebook" → ADB uninstall command
```

**Success criteria**: Natural language → phone operation works.

### Phase 5: Deployment
**Goal**: Deploy to GitHub Pages + production backend

```
1. Build browser UI (connection flow, command interface, output display)
2. Deploy to GitHub Pages
3. Set up production backend (VPS or Cloudflare)
4. Create Termux setup script (one-command install)
5. Document: How to connect your phone
```

**Success criteria**: Anyone with an Android phone can use the service.

---

## Appendix: Key Projects & References

### ADB Protocol
- [ADB Protocol Documentation](https://android.googlesource.com/platform/system/core/+/master/adb/)
- [adbkit](https://github.com/DeviceFarmer/adbkit) -- Node.js ADB client
- [adb.js](https://github.com/adbjs/adb.js) -- Pure JS implementation

### WASM / Emulation
- [v86](https://github.com/copy/v86) -- x86 emulator in WASM
- [Wasmer](https://wasmer.io/) -- WASM runtime
- [Docker+WASM](https://www.docker.com/blog/docker-wasmer-integration/)

### Android Environments
- [Termux](https://termux.com/) -- Linux environment on Android
- [Termux:API](https://wiki.termux.com/wiki/Termux:API) -- API access from Termux
- [proot](https://github.com/proot-me/PRoot) -- Root-less chroot
- [box64](https://github.com/ptitSeb/box64) -- x86 emulator for ARM

### LLM Tools
- [litellm](https://github.com/BerriAI/litellm) -- Unified LLM API proxy
- [ollama](https://github.com/ollama/ollama) -- Local LLM runtime
- [OpenCode (sst)](https://github.com/sst/opencode) -- AI coding CLI

### Tunneling
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Cloudflare Workers](https://workers.cloudflare.com/)
- [ngrok](https://ngrok.com/) -- Alternative tunneling

### Browser USB
- [WebUSB API](https://developer.mozilla.org/en-US/docs/Web/API/WebUSB_API)
- [WebUSB-for-Chrome-Extensions](https://github.com/google/chrome-extensions-samples/tree/main/experimental/webusb)
- [usbip](https://usbip.sourceforge.net/) -- USB over IP

### Inspiration
- [printervention.app](https://printervention.app/details) -- WebUSB + v86 + printer
- [Corellium](https://corellium.com/) -- Cloud Android emulators (enterprise)
