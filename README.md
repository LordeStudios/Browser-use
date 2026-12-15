# Browser-use

<p align="center">
  <img src="assets/logo/browser-use-icon.png" width="96" alt="Browser-use logo" />
</p>

<h1 align="center">Browser-use</h1>

<p align="center">
  A complete local browser, AI agent, and computer-use workstation built by Lorde Studios for Windows Desktop, Android Mobile, Cross-Platform CLI, Ink TUI, Browser Web GUI, and MCP.
</p>

<p align="center">
  <a href="https://lordestudios.github.io/Browser-use/">Website &amp; Docs</a>
  &middot;
  <a href="https://www.npmjs.com/package/lorde-browser-use">npm (lorde-browser-use)</a>
  &middot;
  <a href="https://github.com/LordeStudios/Browser-use/releases/latest">Downloads</a>
</p>

<p align="center">
  <a href="https://github.com/LordeStudios/Browser-use/releases/tag/v0.5.1"><img alt="Desktop release" src="https://img.shields.io/badge/desktop-v0.5.1-2ea043" /></a>
  <a href="https://github.com/LordeStudios/Browser-use/releases/tag/v1.0.4m"><img alt="Mobile release" src="https://img.shields.io/badge/mobile-v1.0.4m-2ea043" /></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64%20%7C%20Android%207.0%2B%20%7C%20CLI%20%26%20Web%20GUI-blue" />
  <img alt="License" src="https://img.shields.io/badge/license-Proprietary%20Freeware-lightgrey" />
</p>

---

Browser-use brings together a visible Chromium browser, human-like pointer motion, zero-dialog file transfers, a one-button live screen and tab recorder, an inbuilt persistent PTY terminal, mobile device emulation, an encrypted password vault, visual DOM attachment cards, cron scheduling, background web research, 32-agent parallel subagents, an MCP server, a standalone browser Web GUI, and a full Android workstation under one shared agent harness. Everything runs locally on your own hardware with any AI model provider you choose.

![Browser-use](assets/screenshots/hero-splash.jpg)

## Quick Links

- **Product website:** https://lordestudios.github.io/Browser-use/
- **Cross-platform CLI, Ink TUI & Browser Web GUI:** `npm install -g lorde-browser-use` (https://www.npmjs.com/package/lorde-browser-use)
- **Windows Desktop & Android Mobile releases:** https://github.com/LordeStudios/Browser-use/releases
- **Machine-readable overview:** [llms.txt](llms.txt) and [llms-full.txt](llms-full.txt)

---

## Core Capabilities

### Human-Like Plotter Pointer Motion & Verified Input
- **Natural trajectory kinematics:** Pointer movement routes through Catmull-Rom spline curves paired with a 5th-degree minimum-jerk velocity profile (`10t^3 - 15t^4 + 6t^5`) and parametric polar arc sampling, producing natural acceleration, cruising speed, and soft landings instead of abrupt coordinate jumps.
- **Dedicated live pointer overlay:** A transparent overlay window (`AgentPointerOverlay`) animates every cursor path visually with per-operation cancellation tracking and non-blocking surface sync.
- **Verified delivery rather than blind dispatch:** Every click reports post-click DOM hit-test coordinates and page event confirmation (`hit`, `lastDown`, `lastUp`, `pageClicks`), scroll commands verify actual document scroll offsets, and occluded windows are surfaced automatically before pointer delivery.
- **Clean human-verification handoff:** Runs inside a persistent Chromium profile with natural pacing and pauses cleanly to notify you when a site asks for human verification, resuming automatically once cleared.

### Zero-Dialog Native File Uploads & Downloads
- Agents handle Open and Save file dialogs directly over multi-tab CDP across Desktop, CLI, and MCP (`Page.setInterceptFileChooserDialog`, `DOM.setFileInputFiles`, `Page.handleFileChooser`, `Browser.setDownloadBehavior`), so uploads and downloads never block on operating system modals or waste agent turns.
- Attach files directly to upload controls, cancel unexpected pickers, route downloads to a chosen folder with live progress tracking, and save files directly with per-tab slot isolation.

### One-Button Live Screen & Background-Tab Recorder
- Built-in recorder drawer muxes crash-safe fragmented MP4 (`H.264/AVC`, with `WebM VP9` fallback) live via bundled `mediabunny` with zero system FFmpeg installation required.
- Record the Browser-use window (even while minimized), the full screen, or a single background web tab (`WebFrameMain`, recording that exact tab even while another tab is active).
- Optional 128 kbps AAC / Opus audio (system loopback audio or isolated tab audio), 1x to 10x timelapse speed, configurable FPS, quality, and auto/custom duration, while keeping the slim recording timer banner excluded from capture frames.

### Inbuilt Persistent PTY Terminal
- Real `node-pty` + `xterm.js` terminal owned by an authenticated local terminal broker in the main runtime.
- Dock inside the browser drawer or detach into a standalone terminal window without terminating or restarting running shells.
- Sessions and scrollback stay alive even across full application restarts and reconnect automatically when you relaunch Browser-use.

### Mobile & Tablet Device Emulation, Rotation & Canvas Zoom
- Built-in hardware profiles (`Pixel 8`, `iPhone 15 Pro`, `iPhone SE`, `iPad Pro 11`, `Galaxy Tab S9`) with true CDP touch event dispatch and visual touch-gesture overlays.
- Instant one-click portrait and landscape rotation on both mobile profiles and desktop viewports with zero page reload.
- Per-profile persistent `Ctrl+Scroll` canvas zoom (`0.5x` to `3.0x`) that scales display touch coordinates cleanly without disturbing layout CSS viewports.

### Encrypted Password Vault & Auto-Login
- Dual-layer encryption backed by OS `safeStorage` (`256-bit` VMK), `HKDF-SHA256`, and per-entry `AES-256-GCM`, with Windows Hello / OS Device Lock gating before revealing, copying, or editing saved credentials.
- Multi-signal capture across standard submits, 2-step flows, and SPAs with a bounded top-right save/update toast and account picker that never blocks clicking the webpage behind it.
- Origin-verified autofill and auto-login automatically pauses on CAPTCHA, OTP, or 2FA fields, and never exposes plaintext passwords to renderer state, console logs, MCP tools, or AI model context.

### Interactive Visual DOM Element Picker (`[DOM 1]` Inline Cards)
- Click the composer crosshair button to pick live elements directly off any webpage with hover outlines and Escape/click handling, chaining `DOM 1`, `DOM 2`, `DOM 3` inline cards directly inside your prompt sentence so the model inspects exact targeted `outerHTML` context alongside your instructions.

### Cron Scheduler & Checkpoint Retry Queue
- In-app 5-field cron scheduler (`@hourly`, `@daily`, `@weekly`, `@monthly`, `@yearly`, plus custom schedules) stored atomically in `schedules.json` with missed-tick coalescing on startup, manual `Start now` triggers, and the `schedule_task` agent tool.
- Retryable failures resume the same occurrence from its saved checkpoint across a 10-step backoff ladder (`20s` up to `10m`) without losing cron cadence.

### Background Meta-Search Research & Cross-Run Knowledge Store
- Asynchronous pure-Node multi-engine meta-search (DuckDuckGo, Bing, Brave, Mojeek, Yahoo, Qwant, Google with Reciprocal Rank Fusion) gathers documentation in the background without blocking or delaying the active agent loop.
- Validated findings feed into a local cross-run knowledge store (`knowledge.json`) with confidence scoring and deduplication so future runs recall proven solutions locally with zero search round trip.

### 32-Agent Parallel Pool, Resident Subagents & Inter-Agent Communication
- **Parallel subagents up to 32 concurrent workers:** Spawn isolated background agents (`task_spawn`) onto dedicated background browser tabs that never steal focus from your active tab.
- **Resident subagents & messaging:** Keep completed workers alive (`retain: true`) with their conversation and tab state intact for follow-up tasks using `agent_message`, `agent_list`, and `agent_close`, alongside `ask_user` interactive choice cards.
- **Physical input arbitration & dual-queue steering:** Serializes shared native desktop mouse and keyboard focus cleanly across agents (`DesktopLease`) while tab-scoped browser automation, file I/O, and terminals execute concurrently.

### Works With Every Coding Agent (65+ MCP Tools)
- Built-in streamable loopback HTTP MCP server with explicit tab binding and short-lived pairing for **Claude Code**, **Codex CLI**, **Cursor**, **Windsurf**, **OpenCode**, and any MCP-compatible client.
- **45+ Browser & Diagnostics MCP tools:** Navigation, managed persistent tabs, DOM snapshots, element picking, verified clicks/drags/typing, plotter strokes, mobile device emulation and rotation, console and network inspection, screenshots, file dialog bridging, download routing, and bounded page fetches.
- **20+ Native Desktop & AGI Computer-Use tools:** `computer_observe`, `computer_pointer`, `computer_stroke`, `computer_keyboard`, `computer_window`, `computer_terminal`, `computer_read`, `computer_write`, `computer_fs`, `computer_fs_batch`, `computer_patch`, `computer_patch_chunk`, `computer_patch_live`, `computer_search`, `computer_index`, `computer_git`, `computer_clipboard`, `computer_screenshot`, `computer_record`, and `computer_resume`.

### Any Model Provider, Vision Delegation, Token Compression, Record & 27 Experts
- **Provider freedom:** Works with local **Ollama**, custom **OpenAI-compatible** servers, **Anthropic SDK** / OpenAI Responses endpoints, **Gemini Code Assist**, **OAuth** accounts (including ChatGPT), and remote cloud providers.
- **Cross-model vision delegation:** When a text-only model needs to inspect a screenshot or recorded frames, the harness automatically delegates image analysis to a vision-capable model on the connection and feeds detailed structural evidence back into your active run without changing models.
- **Adaptive Token Compression & deferred schema loading:** In-process section compression plus monotonic `tool_schema` promotion reduce tool-schema wire bytes by **16% to 18%** while keeping every tool callable.
- **Record & Learn + 27 Structured Experts & Multi-Seat Teams:** 30 Hz local observation (`nativeProbe`) turns real user workflows into human-approved reusable skills (`skill_search`, `skill_run`), paired with 27 built-in domain expert and team packs (`code-reviewer`, `security-auditor`, `ux-reviewer`, `data-analyst`, `seo-specialist`, `research-synthesist`, `test-engineer`, `design-systems`, `contract-reviewer`, `compliance-checker`, `content-team`, `product-team`, `growth-team`, `deal-team`, `investment-team`, `godmod3-unrestricted`).

---

## Screenshots

| Secure MCP pairing | AI providers |
|---|---|
| ![Secure MCP pairing](assets/screenshots/settings-mcp.png) | ![AI providers](assets/screenshots/settings-providers.png) |
| Bind a host and a browser tab, with every paired host listed | Save a connection, test it, and read back the models it serves |

| Screen recorder | Android devices |
|---|---|
| ![Screen recorder](assets/screenshots/screen-recorder.png) | ![Android devices](assets/screenshots/android-devices.jpg) |
| Record the browser window, the full screen or a web tab | Stream a real Android device over ADB and scrcpy |

![Terminal with an agent session](assets/screenshots/terminal-agent.png)

## Downloads

Desktop and mobile are separate builds with separate release tags. Both are closed source and free to download. This repository distributes compiled builds and documentation only.

### Desktop

| Asset | Size | Type |
|---|---|---|
| [Browser-use-0.5.1-setup.exe](https://github.com/LordeStudios/Browser-use/releases/download/v0.5.1/Browser-use-0.5.1-setup.exe) | 152,276,932 bytes (145.2 MB) | Windows installer, Windows 10 and 11 x64, with desktop and start menu shortcuts |
| [Browser-use-0.5.1-portable.exe](https://github.com/LordeStudios/Browser-use/releases/download/v0.5.1/Browser-use-0.5.1-portable.exe) | 152,053,802 bytes (145.0 MB) | Windows portable build, runs without installing |

### Mobile

| Asset | Size | Type |
|---|---|---|
| [browser-use-mobile-1.0.4m.apk](https://github.com/LordeStudios/Browser-use/releases/download/v1.0.4m/browser-use-mobile-1.0.4m.apk) | 453,329,337 bytes (432.3 MB) | Release APK for Android 7.0 and newer, arm64 |

Checksums for both builds are in [RELEASE-CHECKSUMS.txt](RELEASE-CHECKSUMS.txt). The APK is built with the Lorde Studios release key, and Android asks once for permission to install from this source.

## Browser-use Mobile

<p align="center">
  <img src="assets/screenshots/mobile-terminal-claude.png" width="270" alt="Claude Code running in the phone terminal" />
  <img src="assets/screenshots/mobile-experts.png" width="270" alt="Experts library with generated artwork" />
  <img src="assets/screenshots/mobile-connectors.png" width="270" alt="Connectors with official marks" />
</p>

The Android application carries the complete agent workstation natively on the phone:

- **Controls any Android device, including itself:** Pairs over mDNS wireless debugging with just the six-digit code, saves paired devices across restarts, and starts an embedded ADB server on launch.
- **Ships a real Linux environment:** PRoot Linux guest with package manager (`bash`, `python`, `node`, `git`, `Qwen Code`, `Claude Code`) right inside the app terminal.
- **Built-in browser with live action visualizer** and WebGL `PixelCopy` captures.
- **Native notification handling:** Read notifications, open them, reply inline, and dismiss via listener service with zero root and zero accessibility-tree hacks.
- **GODMODE multi-provider race engine (`@godmod`):** Fans prompts across enabled providers, scores responses, drops refusals, delegates vision across models, and keeps active runs alive inside a foreground service across app switches and screen lock.
- **Silent launch updates:** Checks this repository quietly at startup, caches update APKs across interrupted installs, and cleans up once updated.

## Install from npm (CLI, TUI & Browser Web GUI)

```bash
npm install -g lorde-browser-use

browser-use                      # interactive terminal interface (TUI)
browser-use gui --open           # browser web GUI at http://127.0.0.1:4200 (no Electron needed)
browser-use run "open example.com and summarise the page"
browser-use browser install      # download bundled headless Chromium shell once
browser-use doctor               # check Node, browser binary, CDP start time, and GUI status
```

`browser` and `lorde` work as aliases for `browser-use`. Supports Windows, macOS, and Linux on Node.js 20+.

---

## Frequently Asked Questions

**Can I run the Web GUI inside Chrome or Edge without installing the desktop app?**
Yes. Install `npm install -g lorde-browser-use` and run `browser-use gui --open` to serve the full Browser-use workspace locally at `http://127.0.0.1:4200` on Windows, macOS, or Linux.

**Does the built-in screen recorder require FFmpeg, and can it record a background tab?**
No external FFmpeg binary is needed. The bundled `mediabunny` pipeline writes crash-safe fragmented MP4/WebM directly and can capture the Browser-use window (even minimized), full screen, or any specific background web tab with optional system or tab audio and 1x to 10x speed.

**Do inbuilt terminal sessions survive closing and reopening the app?**
Yes. An authenticated local terminal broker owns the `node-pty` processes, so detaching/re-docking or restarting Browser-use reconnects cleanly to your live shell and scrollback.

**How does Browser-use handle native Open/Save dialogs and pointer motion?**
Its multi-tab CDP file dialog bridge intercepts file upload pickers, cancels unwanted dialogs, and routes downloads straight to a chosen directory across Desktop, CLI, and MCP without blocking OS modals. Clicks, drags, and strokes follow Catmull-Rom splines and 5th-degree minimum-jerk velocity curves (`10t^3 - 15t^4 + 6t^5`) with post-click DOM hit-test proof and clean human handoff when verification checks appear.

**Which coding agents can connect over MCP?**
Claude Code, Codex CLI, Cursor, Windsurf, OpenCode, and any client supporting streamable HTTP MCP with explicit per-tab binding and 65+ browser and desktop OS tools.

---

## System Requirements & Compatibility

- **Desktop:** Windows 10 (1809+) or Windows 11 x64, 8 GB RAM recommended, ~462 MB disk space.
- **Mobile:** Android 7.0+ (arm64).
- **CLI & Web GUI:** Node.js 20+ on Windows, macOS, or Linux.

## Security, Support & Publisher

- **Security:** See [SECURITY.md](SECURITY.md) for private vulnerability reporting and safe automation guidance. Note: Windows binaries are not yet Authenticode-certified, so SmartScreen warns on first run; verify checksums in [RELEASE-CHECKSUMS.txt](RELEASE-CHECKSUMS.txt).
- **Support:** See [SUPPORT.md](SUPPORT.md) or open an issue on GitHub.
- **Publisher:** Lorde Studios (`github.com/LordeStudios`). Website: https://lordestudios.github.io/Browser-use/ and https://studios.lordemaximus.com. Proprietary software; repository distributes compiled releases and documentation only.
