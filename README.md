# Browser-use

<p align="center">
  <img src="assets/logo/browser-use-icon.png" width="96" alt="Browser-use logo" />
</p>

<h1 align="center">Browser-use</h1>

<p align="center">
  A visible browser and agent workstation. Desktop for Windows, and a phone app that drives any Android device including the one it runs on.
</p>

<p align="center">
  <a href="https://github.com/LordeStudios/Browser-use/releases/tag/v0.5.1"><img alt="Desktop release" src="https://img.shields.io/badge/desktop-v0.5.1-2ea043" /></a>
  <a href="https://github.com/LordeStudios/Browser-use/releases/tag/v1.0.4m"><img alt="Mobile release" src="https://img.shields.io/badge/mobile-v1.0.4m-2ea043" /></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64%20%7C%20Android%207.0%2B-blue" />
  <img alt="License" src="https://img.shields.io/badge/license-Proprietary-lightgrey" />
</p>

---

Browser-use is two products that share one harness.

**Desktop** is a real Chromium browser with a full automation runtime around it: managed tabs, DevTools protocol control, DOM snapshots, screenshots, native input, an agent chat panel, an MCP server for coding agents, and a terminal. Everything runs locally.

**Mobile** is the same agent and the same harness on a phone, with a Linux environment, its own browser, adb control of any Android device, and native notification handling.

Both are closed source. This repository distributes builds and documentation only.

![Browser-use](assets/screenshots/hero-splash.jpg)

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

Desktop and mobile are separate builds with separate release tags. Pick the table for your platform.

### Desktop

| Asset | Size | Type |
|---|---|---|
| [Browser-use-0.5.1-setup.exe](https://github.com/LordeStudios/Browser-use/releases/download/v0.5.1/Browser-use-0.5.1-setup.exe) | 152,276,932 bytes (145.2 MB) | Windows installer, Windows 10 and 11 x64, with desktop and start menu shortcuts |
| [Browser-use-0.5.1-portable.exe](https://github.com/LordeStudios/Browser-use/releases/download/v0.5.1/Browser-use-0.5.1-portable.exe) | 152,053,802 bytes (145.0 MB) | Windows portable build, runs without installing |

### Mobile

| Asset | Size | Type |
|---|---|---|
| [browser-use-mobile-1.0.4m.apk](https://github.com/LordeStudios/Browser-use/releases/download/v1.0.4m/browser-use-mobile-1.0.4m.apk) | 453,329,337 bytes (432.3 MB) | Signed APK for Android 7.0 and newer, arm64 |

Checksums for both builds are in RELEASE-CHECKSUMS.txt. The APK is signed with the Lorde Studios release key, and Android asks once for permission to install from this source.

## Browser-use Mobile

<p align="center">
  <img src="assets/screenshots/mobile-terminal-claude.png" width="270" alt="Claude Code running in the phone terminal" />
  <img src="assets/screenshots/mobile-experts.png" width="270" alt="Experts library with generated artwork" />
  <img src="assets/screenshots/mobile-connectors.png" width="270" alt="Connectors with official marks" />
</p>

The phone app is not a remote control for the desktop. It carries the harness itself.

- **It controls any Android device, including itself.** Pairing reads the address from the phone's own mDNS advertisement, so the six digit code is the only thing typed. Paired devices are saved records: they survive a restart, reconnect when back in range, and the adb server starts with the app.
- **It ships a Linux environment.** A PRoot guest with a package manager, so coding agents run on the phone. Claude Code is shown above, in the app's own terminal.
- **It ships its own browser** with the Lorde Browser Use harness and a live visualizer for every action.
- **Native notification handling.** Read the shade, open a notification, reply inline, dismiss, all through the app's own listener service, with no accessibility tree and no root.
- **GODMODE multi-provider race engine.** `@godmod` fans prompts across enabled providers, scores answers on the Ultraplinian rubric, drops refusals automatically, and falls back across providers and vision models when a connection fails or refuses.
- **Agentic onboarding and interactive cards.** First-run onboarding leads into live setup, `ask_user` renders single-select and multi-select choice cards inline, and replies include tappable follow-up prompt suggestions and direct folder links.
- **Persistent background runs and failure recovery.** Active agent turns run inside a foreground service when switching apps or locking the screen, recover cleanly across rate limits and non-vision image errors, keep model-switch notices out of user goals, and reset empty-reply retries after each successful response.
- **Domain experts, skills, and connectors.** 22 domain experts and 8 skills backed by local scripts, references, and verification ledgers, plus connectors carrying their official marks.
- **System One models and provider controls.** Custom OpenAI-compatible endpoints, OAuth accounts including a ChatGPT account, and Anthropic SDK providers can be added, configured, or toggled directly by the user or the agent.
- **Appearance, shell, and browser upgrades.** Light and dark themes with live accent propagation, process-tree shell deadlines, WebGL `PixelCopy` captures, and automatic browser-to-chat return timers.
- **Silent launch updates.** Every launch checks this repository quietly, reuses an already downloaded update package if installation is interrupted, and removes the cached installer once updated.

Download the APK from the mobile table in Downloads.

## Install from npm

The command line and the web interface ship as one npm package and work on Windows, macOS and Linux:

```
npm install -g lorde-browser-use

browser-use              # terminal interface
browser-use gui --open   # web interface at http://127.0.0.1:4200, no desktop app
browser-use run "open example.com and summarise the page"
browser-use doctor       # check node, browser and GUI status
```

The package is self contained and does not install Electron. The desktop application below is a separate Windows build.

## Features

- Visible Electron browser application with persistent managed tabs, a tab strip and full browser controls.
- Chromium DevTools Protocol automation: navigation, DOM snapshots, element picking, screenshots, console and network diagnostics.
- Click and drag delivery that is verified rather than assumed. Every click reports what the page received, and a drag resolves exact element centres.
- Native input dispatch: pointer, keyboard, scroll, drag and text input into real pages.
- A live visualizer for agent actions, with a circuit breaker so a stalled animation cannot hold a run.
- MCP server for agent clients: connect Claude Code, Codex and other MCP compatible agents. Session based transport over loopback HTTP with explicit tab binding and a short lived pairing flow.
- Agent workstation: plans, approvals, recovery, evidence tracking and progress visibility in the chat panel, with vision aware model routing and text only fallback.
- Chat tabs with a chat number per window, and conversations named from their content.
- Provider connections: Ollama, cloud endpoints and OpenAI compatible endpoints, configured per session. The effort protocol belongs to the provider.
- Browser only and AGI computer control modes: in AGI mode the agent can also observe and drive the native Windows desktop, with a terminal, clipboard, screenshots and recordings.
- Android integration: paired devices with an ADB and scrcpy based stream, with platform tools bundled.
- Two distribution formats: a standard Windows installer and a fully portable build.

## Installation

### Desktop, installer

1. Download Browser-use-0.5.1-setup.exe from the desktop table in Downloads.
2. Run it and follow the wizard. The installation directory can be changed.
3. Launch Browser-use from the desktop or start menu shortcut.

### Desktop, portable

1. Download Browser-use-0.5.1-portable.exe from the desktop table in Downloads.
2. Run it. The application starts directly, with no installation step.

### Mobile

1. Download browser-use-mobile-1.0.4m.apk from the mobile table in Downloads.
2. Open it and allow installs from this source when Android asks.
3. Launch Browser-use. Every launch checks silently for newer mobile builds and keeps downloaded updates cached until installed.

Verify every download against the published SHA-256 checksums before running it.

## System requirements

- Desktop: Windows 10 (1809 or newer) or Windows 11, 64 bit.
- Mobile: Android 7.0 or newer, arm64.
- About 462 MB of disk space for the installed desktop application, plus space for browser profiles, recordings and downloads.
- 8 GB of RAM recommended for comfortable agent and browser workloads.
- An internet connection for the pages you automate and for cloud model providers, if used.

## Compatibility

- Windows 10 and Windows 11, x64 only.
- Android 7.0 and newer, arm64.
- Works with any website reachable from Chromium.
- MCP clients: any client speaking the Model Context Protocol over streamable HTTP, including Claude Code and Codex CLI.
- Android device integration requires a device with USB debugging or wireless debugging enabled.

## Roadmap

- Code signing for the Windows binaries. The current desktop binaries are not signed, so SmartScreen may warn on first run. Signing is planned for a future release. The Android build is already signed with the release key.
- Desktop streaming refinements. The host side of node pairing and the scrcpy based stream are implemented; setup is being simplified.

## Release history

See the releases page for versioned downloads and notes. Changes are tracked in CHANGELOG.md.

## Security

If you find a vulnerability, please use GitHub's private vulnerability reporting rather than a public issue. Do not include credentials, pairing codes or working exploit details in public posts.

Browser-use controls visible browser tabs and, in AGI mode, native computer surfaces. On mobile it can drive a paired Android device. Use explicit pairing, tab binding and approval controls, and do not automate sensitive accounts or irreversible actions without supervision.

## Support

- Questions and help: the issue tracker. Please search before opening a new issue.
- Bug reports: open an issue with your platform, installation type and the affected surface.
- Product site: studios.lordemaximus.com

## Publisher

Lorde Studios. Official organization: github.com/lordestudios.

Browser-use is proprietary software. This repository distributes builds and documentation only; the implementation source is not public. Third party components keep their own licences, including Electron (MIT), Playwright (Apache-2.0) and the bundled Android platform tools (see the notices inside the application folder).
