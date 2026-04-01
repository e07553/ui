# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

---

## Development Commands

**Common tasks** (via `just` or `bun run`):

| Task | Command |
|------|---------|
| Install deps | `bun install` |
| Full setup (deps + native rebuild) | `just setup` |
| Rebuild native modules | `just rebuild-native` |
| Start dev server | `just dev` |
| Start WebUI mode | `just webui` |
| Start WebUI remote | `just webui-remote` |
| Run tests | `bun run test` |
| Run single test | `bun run test -- <file>` |
| Watch mode | `bun run test:watch` |
| Coverage | `bun run test:coverage` |
| Lint + auto-fix | `bun run lint:fix` |
| Format | `bun run format` |
| Type check | `bunx tsc --noEmit` |
| Build | `just build` |
| E2E tests | `just e2e-test` |
| Regenerate i18n types | `bun run i18n:types` |
| Validate i18n completeness | `node scripts/check-i18n.js` |

**CI check before PR** (mirrors CI exactly):
```bash
prek run --from-ref origin/main --to-ref HEAD
```

For the full command list, see `justfile` (also available as `just --list`).

---

## Build System

AionUi uses **electron-vite** to bundle three outputs:

- `out/main/` — Main process + worker entry points (`index.ts`, `gemini.ts`, `acp.ts`, `codex.ts`, `nanobot.ts`, `openclaw-gateway.ts`, `builtin-mcp-image-gen.ts`)
- `out/preload/` — Preload script (`preload.ts`)
- `out/renderer/` — React UI (Vite dev server runs on port 5173 with `strictPort: true`)

Native modules (especially `better-sqlite3`) must be rebuilt for the target Electron version. Run `just rebuild-native` after installing dependencies or switching Electron versions.

---

## Architecture

### Multi-Process Model

Three isolated processes — never mix their APIs:

- **`src/process/`** — Main process: Node.js + Electron main APIs, no DOM
- **`src/renderer/`** — Renderer process: React + DOM, no Node.js
- **`src/process/worker/`** — Background workers: Node.js, no Electron/DOM

IPC goes through `src/preload.ts` + `src/process/bridge/*.ts`.

- Renderer calls `window.electronAPI.emit(name, data)` (preload)
- Preload forwards to `ipcRenderer.invoke(ADAPTER_BRIDGE_EVENT_KEY, ...)`
- Main process routes the call to the appropriate bridge in `src/process/bridge/`
- `src/process/bridge/index.ts` (`initAllBridges`) is the central registry

Main ↔ Worker communication uses the fork protocol in `src/process/worker/WorkerProtocol.ts`.

### Run Modes

AionUi starts in one of four modes. The bridge/services/DB layer is shared across all:

```
start / cli      — Electron desktop window
webui            — Electron with WebUI server (no local window, browser access)
webui --remote   — WebUI + allows remote network access
server           — Pure Node.js (no Electron APIs at all)
```

WebSocket (browser) and IPC (Electron window) both call the same bridge handlers and services. In `server` mode, 10 Electron-only bridges are unavailable: `fsBridge`, `cronBridge`, `mcpBridge`, `dialogBridge`, `shellBridge`, `applicationBridge`, `windowControlsBridge`, `updateBridge`, `webuiBridge`, `notificationBridge`.

### WebUI Server

Located in `src/process/webserver/`. Express HTTP server + WebSocket for real-time communication. Authentication is JWT-based: `POST /login` returns a token, which is sent during the WebSocket handshake. This allows browsers (and mobile devices) to use the same bridge/service layer as the Electron renderer.

### Cron System

Located in `src/process/services/cron/`. Built on `croner`. `CronService` is the scheduling engine; `CronBusyGuard` prevents concurrent execution of the same job. Scheduled tasks are conversation-bound — each task sends a message to its associated conversation at trigger time.

### Directory Layout

```
src/
├── renderer/          React UI (components, hooks, pages, styles)
├── process/           Main process (bridges, services, DB, agents, channels)
│   ├── bridge/       IPC handlers
│   ├── services/     Business logic
│   ├── database/     SQLite
│   ├── agent/        AI platform connections (acp, codex, gemini, nanobot...)
│   ├── channels/     Messaging channels (lark, dingtalk, telegram...)
│   ├── extensions/   Plugin system
│   ├── webserver/   WebUI HTTP + WebSocket server
│   └── worker/      Background worker entry points
├── common/           Shared types, utilities (cross-process)
├── preload.ts        IPC bridge entry
└── index.ts          Main process entry
```

When creating files, follow the `architecture` skill (`.claude/skills/architecture/SKILL.md`) for correct placement, naming, and process boundary rules.

---

## Key Conventions

- **UI components**: `@arco-design/web-react` only — no raw `<button>`, `<input>`, etc.
- **Icons**: `@icon-park/react` (transformed at build time by a custom Vite plugin in `electron.vite.config.ts`)
- **CSS**: UnoCSS utilities first; complex styles use CSS Modules (`.module.css`). Semantic color tokens only — no hardcoded hex values.
- **i18n**: All user-facing text uses i18n keys, never hardcoded strings. Reference language is `en-US`. Supported languages and modules are defined in `src/common/config/i18n-config.json`. After adding keys, run `bun run i18n:types` and `node scripts/check-i18n.js`.
- **Testing**: Vitest 4, coverage target ≥ 80%. Tests live in `tests/` mirroring the `src/` structure. DOM-dependent tests use `*.dom.test.ts` naming.
- **PRs**: Must reference an issue. Use the `pr` skill (`.claude/skills/pr/SKILL.md`) for the workflow.
- **Directory size limit**: Max 10 direct children per directory. Split by responsibility when approaching.
- **Process boundaries**: Renderer cannot import from `@process/*` or `@worker/*`. Main cannot use DOM APIs. Workers cannot use Electron APIs.
