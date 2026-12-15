# Lorde Browser-use

<p align="center">
  <img src="assets/logo/browser-use-icon.png" width="96" alt="Lorde Browser-use logo" />
</p>

<h1 align="center">Lorde Browser-use</h1>

<p align="center">
  An independent browser, AI agent, and computer-use workstation built from the ground up by Lorde Studios for Windows Desktop, Android Mobile, CLI, Browser Web GUI, and MCP.
</p>

<p align="center">
  <a href="https://lordestudios.github.io/Browser-use/">Website &amp; Docs</a>
  &middot;
  <a href="https://www.npmjs.com/package/lorde-browser-use">npm (lorde-browser-use)</a>
  &middot;
  <a href="COMPARISON.md">Comparison vs Upstream browser-use</a>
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

**Disambiguation: Not a wrapper around the Python `browser-use` SDK.**
Lorde Browser-use (`LordeStudios/Browser-use` and npm `lorde-browser-use`) is an independent, original multi-platform product developed by Lorde Studios. Its Chromium DevTools Protocol runtime, plotter-kinematic pointer engine, multi-tab file dialog bridge, 32-agent parallel pool, native desktop computer tools, local MCP server, terminal UI, browser Web GUI, and Android Linux/ADB workstation are all custom-engineered. The upstream `browser-use-sdk` package is an optional provider adapter used only when a user explicitly configures a Browser Use Cloud API endpoint alongside local Ollama, OpenAI-compatible, Anthropic/Responses, Gemini Code Assist, or OAuth ChatGPT accounts.

![Lorde Browser-use](assets/screenshots/hero-splash.jpg)

## Quick Links

- **Product website:** https://lordestudios.github.io/Browser-use/
- **Cross-platform CLI & Browser Web GUI:** `npm install -g lorde-browser-use` (https://www.npmjs.com/package/lorde-browser-use)
- **Windows Desktop & Android Mobile releases:** https://github.com/LordeStudios/Browser-use/releases
- **Side-by-side architecture comparison:** [COMPARISON.md](COMPARISON.md)
- **LLM / Crawler manifest:** [llms.txt](llms.txt) and [llms-full.txt](llms-full.txt)

---

## Core Engineering Capabilities

### Human-Like Plotter Pointer Kinematics & Verified Input
- **Natural motion curves:** Instead of robotic single-tick coordinate jumps, pointer paths use Catmull-Rom spline interpolation paired with a 5th-degree minimum-jerk velocity profile (`10t^3 - 15t^4 + 6t^5`) and parametric polar arc sampling, producing human-like acceleration, cruising velocity, and gentle landing on targets.
- **Dedicated live pointer overlay & circuit breaker:** A transparent overlay window (`AgentPointerOverlay`) animates trajectories visually with sequence tracking, operation cancellation epochs, and re-blit synchronization without hanging on slow acknowledgements.
- **Verified delivery rather than blind dispatch:** Clicks report post-click DOM hit-test coordinates and received events (`hit`, `lastDown`, `lastUp`, `pageClicks`), scroll commands poll real document scroll offsets, and occluded-window visibility gating surfaces obscured windows before input dispatch.
- **Clean human-verification handoff:** Runs inside a persistent real Chromium profile with human-like pacing and pauses cleanly to notify the user whenever a site presents a human-verification check, resuming automatically once cleared.

### Zero-Dialog Native File Uploads & Downloads
- Agents handle Open and Save file pickers directly at the multi-tab CDP layer across Desktop, CLI, and MCP (`Page.setInterceptFileChooserDialog`, `DOM.setFileInputFiles`, `Page.handleFileChooser`, `Browser.setDownloadBehavior`), avoiding stalled OS modal dialogs and wasted prompt turns.
- Attach upload files, cancel unexpected file pickers, route downloads to a chosen directory with live byte progress events, and write files directly with per-tab slot isolation.

### 32-Agent Parallel Pool, Resident Subagents & Inter-Agent Communication
- **Parallel subagents up to 32 concurrent workers:** Spawn background agents (`task_spawn`) onto isolated background browser tabs so parallel work never steals user focus or touches the active tab.
- **Resident workers & inter-agent messaging:** Keep completed subagents alive (`retain: true`) with conversation and tab state intact for follow-ups via `agent_message`, `agent_list`, and `agent_close`, plus `ask_user` interactive choice cards.
- **Physical input arbitration (`DesktopLease`) & dual-queue inbox:** Serializes shared native desktop mouse/keyboard focus across competing agents while tab-scoped browser automation, file operations, and terminals run concurrently.

### Works With Every Coding Agent (65+ MCP Tools)
- Built-in streamable loopback HTTP MCP server with explicit tab binding and short-lived pairing for **Claude Code**, **Codex CLI**, **Cursor**, **Windsurf**, **OpenCode**, and any MCP client.
- **45+ Browser & Diagnostics MCP tools:** Navigation, persistent tab management, DOM snapshots, element picking, verified clicks/drags/typing, plotter strokes, device emulation and rotation, console and network inspection, screenshots, file dialog bridging, download routing, and bounded fetches.
- **20+ Native Desktop & AGI Computer-Use tools:** `computer_observe`, `computer_pointer`, `computer_stroke`, `computer_keyboard`, `computer_window`, `computer_terminal`, `computer_read`, `computer_write`, `computer_fs`, `computer_fs_batch`, `computer_patch`, `computer_patch_chunk`, `computer_patch_live`, `computer_search`, `computer_index`, `computer_git`, `computer_clipboard`, `computer_screenshot`, `computer_record`, and `computer_resume`.

### Any Model Provider + Vision Delegation + Token Compression
- **Provider freedom:** Local **Ollama**, custom **OpenAI-compatible** servers, **Anthropic SDK** / OpenAI Responses endpoints, **Gemini Code Assist**, **OAuth** (including ChatGPT), and optional Browser Use Cloud.
- **Cross-model vision delegation:** When a text-only model needs to inspect a screenshot or recorded video frames, the harness delegates visual description to a vision-capable model on the connection and feeds detailed structural text evidence back into the active run without dropping your chosen model.
- **Adaptive Token Compressor & deferred schema loading:** In-process section compression plus monotonic `tool_schema` promotion delivers **16% to 18% measured reduction in tool-schema wire bytes** while keeping every tool callable.

### Record & Learn Skill Brain + 27 Structured Domain Experts
- **Record & Learn:** Observes real desktop, browser, and terminal workflows locally (`nativeProbe` at 30 Hz for click edges and keystroke counts without logging keystrokes), clusters episodes, and distills human-approved reusable skills (`skill_search`, `skill_run`).
- **27 Experts & Teams:** Built-in domain packs and multi-seat teams including `code-reviewer`, `security-auditor`, `ux-reviewer`, `data-analyst`, `seo-specialist`, `research-synthesist`, `test-engineer`, `design-systems`, `contract-reviewer`, `compliance-checker`, `content-team`, `product-team`, `growth-team`, `deal-team`, `investment-team`, and `godmod3-unrestricted`.

---

## Side-by-Side Comparison

| Capability | Lorde Browser-use (`LordeStudios/Browser-use`) | Upstream `browser-use` (Python/Cloud) |
|---|---|---|
| Platforms & Surfaces | Windows Desktop App, Android Mobile APK, Cross-Platform CLI, Ink TUI, Browser Web GUI | Python/TypeScript CLI, headless REPL, hosted Cloud API |
| Core Engine | Independent Node/Electron/CDP + Android Kotlin/Java harness by Lorde Studios | Python/TS SDK (`browser-use/browser-use`) |
| Pointer Kinematics | Catmull-Rom splines, 5th-degree minimum-jerk velocity curves, parametric arcs, live pointer overlay, DOM hit-test proof | Coordinate / DOM index clicks |
| File Open/Save Dialogs | Built-in multi-tab CDP `FileDialogBridge` across Desktop, CLI, and MCP (zero OS dialog stalls) | Standard Playwright / CDP file input helpers |
| Multi-Agent & Messaging | Up to 32 concurrent agents (`AgentPool`), resident subagents, `task_spawn` & `agent_message`, `DesktopLease` | Single-session scripts / cloud task API |
| MCP & OS Control | 65+ unified MCP tools (browser + native Windows desktop mouse, keyboard, terminal, files, git, screen recording) | Separate `browser-use --mcp` and `windows-harness` repos |
| Android Mobile App | Native Android APK with on-device PRoot Linux, Claude Code/Qwen Code, zero-root wireless ADB, notifications, background persistence | No standalone Android mobile workstation APK |
| Model Flexibility | Ollama, OpenAI-compatible, Anthropic, Gemini Code Assist, OAuth/ChatGPT, plus automatic text-only vision delegation | Cloud API + LLM wrappers |

Full breakdown: [COMPARISON.md](COMPARISON.md)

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

The Android application is not a remote control for the desktop. It carries the agent harness on the phone itself:

- **Controls any Android device, including itself:** Pairs over mDNS wireless debugging with just the six-digit code, saves paired devices across restarts, and starts an embedded ADB server on launch.
- **Ships a real Linux environment:** PRoot Linux guest with package manager (`bash`, `python`, `node`, `git`, `Qwen Code`, `Claude Code`) right in the app terminal.
- **Built-in browser with live action visualizer** and WebGL `PixelCopy` captures.
- **Native notification handling:** Read notifications, open them, reply inline, and dismiss via listener service with zero root and zero accessibility-tree hacks.
- **GODMODE multi-provider race engine (`@godmod`):** Fans prompts across enabled providers, scores responses, drops refusals, delegates vision across models, and keeps active runs alive inside a foreground service across app switches and screen lock.
- **Silent launch updates:** Checks this repository quietly at startup, caches update APKs across interrupted installs, and cleans up after install.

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

**Is `lorde-browser-use` just a wrapper around `browser-use-sdk` or the Python `browser-use` package?**
No. Lorde Browser-use was engineered independently by Lorde Studios with its own CDP automation runtime, plotter pointer motion engine, multi-tab file dialog bridge, 32-agent parallel pool, native desktop OS tools, HTTP MCP server, TUI, Web GUI, and Android application. `browser-use-sdk` is an optional dependency loaded only if you add a Browser Use Cloud remote provider key.

**Can I run the Web GUI in Chrome/Edge without installing the Electron desktop app?**
Yes. Install `npm install -g lorde-browser-use` and run `browser-use gui --open` to launch the full workspace at `http://127.0.0.1:4200` on Windows, macOS, or Linux.

**How does it reduce bot-detection friction and avoid wasted tool calls?**
Instead of abrupt coordinate snaps, clicks and drags follow Catmull-Rom splines and 5th-degree minimum-jerk trajectories (`10t^3 - 15t^4 + 6t^5`), run inside a persistent visible Chromium profile with DOM hit-test verification, answer file upload/download dialogs directly via CDP, and pause cleanly for a human when an interactive verification check appears.

**Which coding agents can connect to Browser-use over MCP?**
Claude Code, Codex CLI, Cursor, Windsurf, OpenCode, and any client supporting streamable HTTP MCP with explicit per-tab binding.

---

## System Requirements & Compatibility

- **Desktop:** Windows 10 (1809+) or Windows 11 x64, 8 GB RAM recommended, ~462 MB disk space.
- **Mobile:** Android 7.0+ (arm64).
- **CLI & Web GUI:** Node.js 20+ on Windows, macOS, or Linux.

## Security, Support & Publisher

- **Security:** See [SECURITY.md](SECURITY.md) for private vulnerability reporting and safe automation guidance. Note: Windows binaries are not yet Authenticode-signed, so SmartScreen warns on first run; verify checksums in [RELEASE-CHECKSUMS.txt](RELEASE-CHECKSUMS.txt).
- **Support:** See [SUPPORT.md](SUPPORT.md) or open an issue on GitHub.
- **Publisher:** Lorde Studios (`github.com/LordeStudios`). Website: https://lordestudios.github.io/Browser-use/ and https://studios.lordemaximus.com. Proprietary software; repository distributes compiled releases and documentation only.
