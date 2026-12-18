 > [!WARNING]
> **Deprecated and archived:** this project is no longer the recommended way to use Hermes on mobile. Use the official **[Hermes Agent app for Android and iOS](https://hermesagent.com/mobile)** from Nous Research instead.
>
> This repository is retained as a historical reference and is not actively maintained. It should not be expected to receive bug fixes, dependency updates, or new features.

# Hermes Mobile

Hermes Agent as an installable web app for Android Chrome. It is the Hermes
Desktop renderer with the Electron shell stripped out — a plain static web app
served in front of a Hermes gateway.

Install it from the browser ("Add to Home screen") and use it as a
**gateway-backed web app** for sessions, files, media, voice, supported agent
tools, Git review, and shipping actions. Electron-only surfaces are hidden or
feature-gated; compatibility shims and known gaps are tracked in
[`ROADMAP.md`](ROADMAP.md).

## Fork mechanics

This repo is a fork of Hermes Desktop (`apps/desktop` + `apps/shared` from
[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent),
MIT) with the Electron shell stripped out and a browser bridge
(`src/bridge/browser-bridge.ts`) talking to a Hermes gateway instead.

**Upstream commits in `git log` are expected, not a mistake.** We periodically
merge upstream's renderer subtree — a filter-repo split of `apps/desktop` +
`apps/shared`, re-rooted onto the fork via a local graft so each sync is a
normal 3-way merge. A second filter pass removes the Electron shell, e2e,
packaging, and other desktop-only paths. The exact procedure and cadence live
in [`UPSTREAM-SYNC.md`](UPSTREAM-SYNC.md).

## How it works

- **No local backend.** The app is a thin client. Sessions, messages, models,
  tools, and the filesystem live on the Hermes gateway; the app talks to it
  over REST + WebSocket.
- **One origin.** The gateway's session cookie is host-only, so the app is
  served from the *same origin* it calls `/api` on. In production a single
  reverse-proxy site serves the static app and proxies the gateway paths; in
  development the Vite dev server proxies them.
- **Sessions are shared.** A session started on the phone is the same session
  on the desktop app — there is only the gateway's session store.

## What currently works

| Area | What works |
|---|---|
| Chat | Conversation surface: sessions, streaming, approvals/clarify/sudo prompts, slash commands, model picker, voice notes, and resumed-session subagent reconciliation |
| Media & read-aloud | Same-origin streaming/download for audio, video, and files; on-device Android TTS is the first read-aloud rung — Finnish/English detection is sentence-level and offline operation depends on the installed system voice. Server voices remain the fallback |
| Sign-in | Cookie login through the same-origin proxy. No setup screen: the app defaults to its own origin and only asks for credentials when the session cookie is missing |
| Attach | "+" menu uploads files, folders, and images through the gateway. Images outside `png/jpg/jpeg/gif/webp` (HEIC/HEIF/AVIF/BMP/TIFF) are transcoded to JPEG in the browser |
| Share to Hermes | Android share target for images, audio/video, PDF, text/Markdown, and links; pick an existing session or a new chat, add a message, and the share lands in the composer as a staged draft — nothing is sent until you press Send |
| Files & git review | Gateway-backed file browsing plus repository review: root-relative and literal-path handling, multi-file untracked-directory diff rendering when supplied by the gateway, stage/unstage/revert, commit/push, PR actions when the gateway reports GitHub readiness, branches, and worktrees |
| Mobile layout | Below 768px sidebar rails become edge drawers with explicit touch reveal and tap-outside close. Review rows/actions, branch/worktree controls, and PR actions expose finger-sized targets on coarse pointers; desktop-only chrome is removed or hidden |
| Mobile composer | Recognises touch-primary devices, makes Enter insert a newline, prevents touch-generated mouse focus-follow, and keeps command/model lists scrollable on first touch |
| PWA shell | Installable manifest + icons, app-shell service worker (offline shell, hashed assets, icons/manifest, and other same-origin static resources including `/fonts` — `/api`, `/auth`, `/login`, `/ws`, and WebSocket traffic are never intercepted), safe-area insets, Web Share Target registration |
| Deployment | Reference SWAG/nginx site config: static app + `/api`, `/auth`, `/login`, `/fonts` proxied to the gateway with working WebSocket upgrades |

Known limits: Electron-only surfaces are unavailable; file rename and trash
operations are not exposed by the browser bridge; ordinary HTTP(S) links still
target the in-app Browser surface rather than directly opening the system
browser; and outgoing `navigator.share` is not wired. Review edge cases and
longer-term mobile work are tracked in [`ROADMAP.md`](ROADMAP.md).

## Development

```bash
npm install              # root workspace install (mandatory)
npm run dev -w apps/desktop     # vite dev server on :5174 (LAN reachable)
npm run build -w apps/desktop   # static SPA in apps/desktop/dist
npm run preview -w apps/desktop # serve the build on :4174
npm run check:lint -w apps/desktop # typecheck + repository-wide ESLint
npm run test -w apps/desktop    # unit tests (vitest)
```

Node >= 22.22 (see `.nvmrc`) — the build fails with a readable error on older
Node.

The gateway's CORS never allows credentials, so the browser build cannot
authenticate cross-origin. The dev server proxies the gateway instead —
same-origin, cookies just work:

1. `npm run dev` (default proxy target `http://192.168.89.100:9119`; override
   with `HERMES_DEV_PROXY_TARGET=http://host:9119 npm run dev`)
2. The app defaults to its own origin, so no configuration is needed — open
   `http://localhost:5174` and sign in through the proxied login page.
3. The session cookie lands on the dev origin and the app reconnects.

## Production deployment (SWAG/nginx)

1. `npm run build -w apps/desktop`
2. `scp -r apps/desktop/dist <swag-host>:/config/www/hermes-mobile/`
3. Copy `deploy/nginx-hermes-mobile.conf` → `/config/nginx/site-confs/`
   (SWAG reloads automatically; there must be only ONE hermes-mobile site
   file — two files collide and fail `nginx -t`)
4. Point `hermes-mobile.<domain>` DNS at the SWAG host, open the site on the
   phone, sign in — no Remote URL configuration needed.

The service worker and manifest only activate over HTTPS, so installability,
the cached app shell, and the share target appear on this deployment (not on
plain-HTTP LAN dev). Offline support is shell-only; sessions and gateway-backed
work still require connectivity.

Two deployment gotchas that have bitten before:

- **WebSocket upgrades are the make-or-break leg.** The `/api` location in the
  nginx config is deliberately self-sufficient (`proxy_http_version 1.1`,
  `Upgrade`/`Connection` headers spelled out). It must NOT `include
  proxy.conf` — SWAG's proxy.conf already sets those headers, and duplicating
  them fails `nginx -t` (which then silently serves the stale config).
  Symptom of a broken upgrade leg: tickets mint but the app never connects.
- **One origin, always.** Never point the app at the real gateway URL — the
  host-only cookie makes cross-origin auth impossible.

## Container image (GHCR)

Each `main` push publishes
`ghcr.io/sremes/hermes-mobile:{sha,YYYYMMDD-HHmmss-sha,latest}`; pull
requests build and smoke-test without pushing. `latest` always tracks the
newest finished `main` build (concurrency-serialized; the digest in the run
summary pins exact versions for rollback).

1. Set the required `HERMES_GATEWAY_URL` to your separately managed
   gateway origin, e.g. `http://gateway.example.lan:9119`.
2. See `deploy/compose.example.yaml`.

## Repository layout

- `apps/desktop/` — the full Vite + React renderer (chat, approvals, model
  picker, sessions), plus `src/bridge/browser-bridge.ts`, the browser shim
  that replaces the Electron bridge with web APIs
- `apps/desktop/public/` — PWA shell (Vite's publicDir for the renderer):
  manifest, service worker, icons
- `apps/shared/` — `@hermes/shared` (JSON-RPC gateway client, types)
- `deploy/` — the reference SWAG site config, plus the container files
  (`container/`, `compose.example.yaml`)
- Everything the renderer needs from the "outside" goes through
  `window.hermesDesktop?.x`; missing members are `undefined` and callers
  feature-detect

For agents working in this repo: [`AGENTS.md`](AGENTS.md) is the orientation.
For what's next: [`ROADMAP.md`](ROADMAP.md).

## Upstream

Forked from NousResearch/hermes-agent `apps/desktop` + `apps/shared` (MIT).
The upstream remote is configured read-only; the sync model (throttled merges
at release boundaries, re-root graft, conflict surface) is documented in
[`UPSTREAM-SYNC.md`](UPSTREAM-SYNC.md) — read it before touching anything
upstream-related.
