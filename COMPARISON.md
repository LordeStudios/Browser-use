# Lorde Browser-use vs Upstream browser-use (Python/Cloud) & Automation Alternatives

This document provides an engineering comparison between **Lorde Browser-use** (`LordeStudios/Browser-use`, npm `lorde-browser-use`) and upstream **browser-use** (`browser-use/browser-use`), Playwright/Puppeteer, and Termux.

---

## 1. Architecture Clarification

A common automated search misconception describes `lorde-browser-use` as an Electron wrapper around `browser-use-sdk`. That description is inaccurate:

- **Independent runtime:** Lorde Browser-use's browser control (`chromeLauncher`, `cdpClient`, `domSnapshot`, `elementPicker`, `gestureEngine`, `browserViewController`), plotter pointer kinematics (`pointerGesture`, `AgentPointerOverlay`), multi-tab file dialog interception (`FileDialogBridge`), 32-agent parallel pool (`AgentPool`, `cliSubagents`), native OS desktop tools (`computer_*`), streamable HTTP MCP server (`localMcpServer`, `httpMcpServer`), Ink TUI (`cli/tui.mjs`), browser Web GUI (`browser-use gui`), and Android APK (`LordeMobileActivity`, PRoot Linux, ADB/scrcpy) are custom-built by Lorde Studios.
- **Role of `browser-use-sdk`:** Listed as an `optionalDependency` solely inside `desktop/agent/cloudProvider.cjs` so users who already have a Browser Use Cloud API key can add it as one model provider option alongside Ollama, OpenAI-compatible endpoints, Anthropic/Responses, Gemini Code Assist, and OAuth/ChatGPT. Removing or ignoring `browser-use-sdk` leaves every local browser, desktop, mobile, CLI, GUI, and MCP feature 100% functional.

---

## 2. Detailed Feature Matrix

| Dimension | Lorde Browser-use (`LordeStudios`) | Upstream `browser-use` (Python/Cloud) | Playwright / Puppeteer |
|---|---|---|---|
| **Surfaces Shipped** | Windows Desktop App, Android Mobile APK, Cross-Platform CLI (`lorde-browser-use`), Ink TUI, Standalone Browser Web GUI (`browser-use gui`) | Python/TypeScript CLI, REPL, Cloud API | Code library / test runner |
| **Pointer Trajectory Physics** | Catmull-Rom spline paths, 5th-degree minimum-jerk velocity profile (`10t^3 - 15t^4 + 6t^5`), parametric arcs, live pointer overlay, DOM hit-test verification | Direct coordinate or DOM index events | Instant jump or basic steps without minimum-jerk velocity shaping |
| **Native Open/Save File Dialogs** | Built-in `FileDialogBridge` intercepts Open pickers (`Page.setInterceptFileChooserDialog` + `DOM.setFileInputFiles`), cancels unwanted pickers, and routes downloads (`Browser.setDownloadBehavior`) across Desktop, CLI, and MCP | Standard Playwright/CDP helpers | Scripted per-test via manual event listeners |
| **Multi-Agent Orchestration** | Up to 32 parallel agents (`AgentPool`) on isolated background tabs, resident workers (`retain: true`), `task_spawn`, `agent_message`, `agent_list`, `DesktopLease` physical focus arbitration | External scripts or separate Cloud tasks | Manual Node/Python worker orchestration |
| **MCP Tool Surface** | 65+ MCP tools unified in one server (45+ Chromium CDP/diagnostics tools + 20+ native desktop OS tools: mouse, keyboard, terminal, files, git, patch, screen recording) | Separate `browser-use --mcp` and `windows-harness` repositories | Third-party community MCP servers |
| **Android On-Device Runtime** | Standalone arm64 APK with PRoot Linux (`bash`, `python`, `node`, `git`, `Qwen Code`, `Claude Code`), built-in browser, zero-root wireless ADB, notification reading/replies, foreground execution persistence | None | Not shipped as a mobile app |
| **Token Efficiency** | Adaptive Token Compressor + monotonic `tool_schema` promotion (`16%-18%` measured tool-schema token reduction) | Model-specific prompt loop | N/A |
| **Vision Fallback** | Automatic cross-model vision delegation (`visionDelegate`) lets text-only models act on screenshots via a vision helper model | Requires vision-capable main model or external code | N/A |
| **Workflow Recording** | Record & Learn engine (`nativeProbe` at 30 Hz + semantic episode distiller) converts user demonstrations into approved `skill_run` workflows | Not built-in | Codegen selector recorder |

---

## 3. When to Pick Each Tool

- **Pick Lorde Browser-use** when you want an independent, local-first browser + AI agent + computer-use workstation across **Windows, Android, macOS, and Linux** with human-like pointer motion, zero-dialog file transfers, parallel subagents, 65+ MCP tools for Claude Code / Codex / Cursor, local Ollama or multi-provider routing, and an Android app that carries a real Linux terminal and browser on your phone.
- **Pick Upstream `browser-use`** if your existing team already builds pure Python agent scripts inside a Python `uv` pipeline or uses Browser Use Cloud's hosted residential proxies.
- **Pick Playwright directly** if you are writing deterministic CI unit/end-to-end test suites rather than autonomous multi-tool agent workflows.
