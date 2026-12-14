# Changelog

## Mobile 1.0.4m, 2026-12-14

- GODMODE race engine: multi-provider discovery and round-robin fan-out, adaptive framing waves, Ultraplinian response scoring, hard refusal exclusion, automatic race fallback when guarded models refuse or connections fail, cross-model subagent vision routing, and image inspection over Responses endpoints.
- Agentic onboarding and structured choice cards: first-run onboarding leads straight into setup, interactive single-select and multi-select cards render inline with custom input and step navigation, empty-chat suggestions drop incomplete placeholders, and prompt pills in replies route back into chat.
- Failure recovery and background execution: active agent runs stay alive inside a foreground service when switching apps or locking the screen with battery-kill recovery on relaunch, text-only model image rejections fall back safely, silent status notices keep model-switch context out of user goals, and empty-reply counters reset after each successful response (limit raised to 5).
- Domain experts and skills: 22 domain experts and 8 skills upgraded with local tools, reference modules, and verification ledgers.
- Provider management and custom endpoints: Custom OpenAI-compatible provider setup added to Settings, alongside agent controls to list, add, toggle, and remove providers with live model picker synchronization.
- Shell, browser, explorer, and appearance: process-tree shell timeouts for Linux guest commands, composited GPU browser screenshots, in-app folder explorer links from chat output, touch-safe message pills, light and dark themes with live accent propagation, and compulsory silent launch update checks that reuse downloaded APKs until installed.

## 0.4.0, 2026-11-14

- Agent core rebuilt on a single control loop: one owner for prompt, memory, recovery, tool execution and errors. Shorter instructions, faster decisions, fewer stalls and less repeated work on long tasks.
- File dialogs handled by the agent: attach files, cancel a picker and route downloads to a chosen directory, in the desktop app, the CLI and over MCP.
- New npm package `lorde-browser-use` with the terminal interface and a web interface that runs without the desktop app (`browser-use gui`), plus `browser-use doctor` and a bash installer.
- Accuracy fixes: screenshot coordinates at non-100% display scaling, click results that always report what happened, disabled controls refused with a reason, page text readable without dumping HTML, and selector queries that return non-interactive nodes.

## 0.3.6, 2026-11-08

- Windows installer and portable distribution built from the current private Browser-use source.
- Electron desktop browser surface with persistent managed tabs.
- MCP pairing, explicit tab binding and session-based loopback transport.
- Browser automation, diagnostics, screenshots and native computer-control tools.
- Agent progress, recovery, vision fallback and batching improvements.
- Optional Hybrid Computer Use integration remains disabled by default and requires a separately configured sidecar.

Release availability and checksums are recorded on the GitHub Release page.
