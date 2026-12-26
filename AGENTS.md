# AGENTS.md

BulkSender is a Windows-targeted desktop app for local WhatsApp bulk messaging. `server.js` is the whole Express backend + WhatsApp automation and serves `public/`; `electron-main.js` embeds that server in an Electron window. The frontend is static (no build step) and there is no test, lint, or typecheck setup.

## Commands & verification

- `npm install`, then `npm start` (alias `npm run dev`) runs `node server.js` at `http://localhost:5000` (Node >= 18). On Linux without Puppeteer's Chrome, `findChromePath()` falls back to an installed Chrome/Chromium/Brave; `PUPPETEER_EXECUTABLE_PATH` overrides it.
- `npm run desktop` runs Electron directly (`electron .`) for dev.
- `npm run download:chrome` runs `scripts/prepare-puppeteer-cache.ps1` to populate `.puppeteer-cache` (Windows/PowerShell only; required before packaging).
- `npm run dist:win` builds `dist/BulkSender-Setup-<version>.exe` via `download:chrome && electron-builder --win nsis --publish never`; `npm run pack:win` builds unpacked output. Both are Windows-only. `--publish never` is required so tag builds don't fail looking for `GH_TOKEN`; the workflow publishes releases itself.
- No tests/lint/typecheck commands exist. For JS edits, run `node --check server.js electron-main.js public/app.js` and smoke-test the server/API manually; do not assume or add test tooling unless asked.
- `.github/workflows/windows-release.yml` runs `npm ci` + `npm run dist:win` on `windows-latest` (Node 20), triggered by pushes to `main`, `v*` tags, or manual dispatch. Every run uploads the installer artifact; tag runs also publish it to a GitHub Release. Keep `package.json` version, `CHANGELOG.md`, and the `BulkSender v...` startup banner in `server.js` in sync.

## WhatsApp send/version invariants (do not regress)

- `sendWhatsAppMessage()` in `server.js` attempts each send exactly once. Never add a retry/resend loop around `waClient.sendMessage`: WhatsApp Web drift can resolve `undefined` or throw after the message was delivered, and retrying caused duplicate messages (v2.0.2). The code instead verifies delivery via the chat store (`verifyMessageDelivered`) and treats verified delivery as sent.
- WhatsApp Web is loaded live with `webVersionCache: { type: 'none' }`, a modern desktop user agent, and `authTimeoutMs: 120000` (see `initWhatsApp()` in `server.js`). Do not re-introduce a bundled pinned index.html or stale `.wwebjs_cache` HTML: WhatsApp removes old `static.whatsapp.net` asset hashes and the page then never boots. `whatsapp-web.js` is `^1.34.8` (lockfile 1.34.8) for current WhatsApp Web compatibility; upgrade carefully and verify `/api/connect` produces a QR (`/api/qr` reaches `state: 'qr'` with `qr` data).
- `patchWhatsAppPageLoad()` in `server.js` patches the same Puppeteer instance whatsapp-web.js uses so its `https://web.whatsapp.com/` navigation waits for `domcontentloaded` with a 120s timeout instead of `load` with no timeout (stalled static assets otherwise hang forever). Keep this workaround and the shared-puppeteer resolution; connection failures are exposed as `error` in `/api/qr` and must reset the connect UI with a toast, not spin forever.
- `message_ack` updates delivery status in both live `messageLogs` and persisted `allHistory` (debounced save plus save at batch end/shutdown). Preserve this when editing send/history code.
- `/api/send` sanitizes media filenames (`basename` + regex), deletes temporary numbers files after parsing, cleans up uploaded media on every batch/request exit path, and returns 400 for unreadable numbers files. Keep these cleanup/security paths intact.
- `public/app.js` renders log/history rows and toasts with `innerHTML`; use the existing `escapeHtml()` helper for any server-supplied strings added to those templates.

## Architecture, data, config

- `DATA_DIR` is `BULKSENDER_DATA_DIR` or the repo root (`__dirname` in `server.js`). It contains `.env`, `history.json`, `uploads/`, and `.wwebjs_auth/` (WhatsApp session); legacy `.wwebjs_cache/` files are ignored now that WhatsApp Web loads live. CLI dev runs use the repo root; Electron sets `BULKSENDER_DATA_DIR=app.getPath('userData')`, so the installed app and `npm start` have separate sessions/history.
- Env loads twice: `dotenv.config()` from cwd, then `<DATA_DIR>/.env` with `override: true`. `POST /api/settings/save` rewrites `<DATA_DIR>/.env`; changes require a restart. Default port is 5000. `BulkSender.vbs` and `run.bat` hardcode port 5000 when launching/opening the browser.
- All routes are inline in `server.js` (no router modules) and state is module-level mutable vars. `/api/connect` starts WhatsApp; startup auto-initializes it only when `<DATA_DIR>/.wwebjs_auth/` is non-empty. Key routes: `/api/qr`, `/api/disconnect`, `/api/send`, `/api/cancel`, `/api/status`, `/api/history*`, `/api/settings*`, `/api/clear-logs`, `/api/quit`.
- `electron-main.js` sets `BULKSENDER_DESKTOP=true`, `BULKSENDER_DATA_DIR`, and `PUPPETEER_CACHE_DIR` (packaged: `resources/puppeteer` from `extraResources`; dev: `.puppeteer-cache`), requires `./server` in-process, waits for `http://127.0.0.1:PORT`, then opens a window/tray. `BULKSENDER_DESKTOP=true` makes `server.js` skip its own `systray` (which is otherwise Windows-only); window close hides instead of quitting.
- `electron-builder.build.files` is an explicit allowlist (`electron-main.js`, `server.js`, `package.json`, `public/**`, `assets/**`, `node_modules/**`). Add any new runtime files there to ship them.
- `public/dashboard.html`, `public/app.js`, and `public/styles.css` are loaded directly; Bootstrap, Font Awesome, and Inter come from CDNs, so the UI needs internet access. Backend/frontend communicate only through the `server.js` `/api/*` routes.
- Existing JS uses 4-space indentation and single quotes; `CONTRIBUTING.md` claims 2 spaces, so match the file you are editing.
- Windows launchers live at repo root: `install.bat` (deps, shortcuts, default `.env`), `BulkSender.vbs` (silent `node server.js > logs.txt`), `run.bat`, `stop.bat` (kills all `node.exe`), `uninstall.bat`, `package-for-share.bat` (hardcoded file allowlist; add new shareable top-level files there), and `scripts/*.ps1` helpers.
- README details are partly stale (e.g. Electron listed as future, structure omits `electron-main.js` and `.github/workflows/`). Trust `package.json`, `server.js`, and the workflow.
