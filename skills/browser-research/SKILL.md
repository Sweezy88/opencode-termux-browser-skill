---
name: browser-research
description: Use for ALL web research — araştır, bak, kontrol et, oku, bul, web'de ara, giriş yap, login, şifre, 2FA, onay requests. Gathers web content through the real browser (OpenCode Browse MCP driving Firefox via WebDriver BiDi) instead of plain websearch/webfetch, so JavaScript-heavy pages, Cloudflare-protected sites, PDFs and photo/image content are read like a human. Includes headed mode (Termux:X11 display on the phone) where the user manually types passwords/2FA codes and clicks captcha/approval checkboxes while the agent pauses and resumes. Trigger whenever the user asks to research, look up, verify, read, or log into anything on the web.
---

# Browser-first research (Termux + proot + OpenCode Browse)

## Hard rule

Web research ALWAYS goes through the real browser (`browse_*` tools).
Do NOT use plain `websearch`/`webfetch` to gather research content — they miss
JavaScript-rendered pages, bot-managed walls, PDFs and images. Plain fetch/search
is a fallback only after a real browser attempt has failed, and then say so
explicitly in the answer.

## Environment (adapt paths to your machine)

- Agent runs in Android proot (Termux, rootless). There is no desktop Chrome usable
  here: Chrome inside proot dies with SIGTRAP (the V8 sandbox 4 GiB reservation
  fails under proot) — do not waste time retrying Chrome in proot.
- Browser = OpenCode Browse MCP server (`~/.local/bin/browse mcp`, relay
  `127.0.0.1:19988`) driving Firefox over WebDriver BiDi with a dedicated profile
  (`~/.local/share/browse/profiles/firefox`). No browser extension is required.
  Install Browse with: `curl -fsSL https://opencode.ai/browse/install | bash`
- `<FIREFOX_BIN>` below = the path to your Firefox binary. Find yours with
  `which firefox`, or download a Firefox tarball for your architecture, extract
  it, and use its `firefox` launcher script.
- Tools available to the agent: `browse_navigate`, `browse_snapshot`, `browse_click`,
  `browse_fill`, `browse_type`, `browse_press`, `browse_wait_for`, `browse_eval`,
  `browse_screenshot`, `browse_tabs`, `browse_status`, `browse_scroll`, `browse_hover`.

## Resource rule (phone RAM/battery — important)

Firefox is heavy: several hundred MB RSS idle, well over 1 GB with a few tabs.
The relay+MCP are tiny (~20 MB) and may stay. Therefore:

- Launch Firefox **only when research is actually needed**, never at session start.
- Keep at most **3 tabs** open; close each tab when its content is captured.
- When the research task is finished, **disconnect Firefox to free RAM**:
  `~/.local/bin/browse disconnect firefox` (via bash). Relaunch takes ~20 s.
- Keep Firefox connected only during one continuous research task, then disconnect.

## Connect headless (only if browse_status shows no browser)

1. Call `browse_status`. If `browserConnected` is true, go straight to navigating.
2. Otherwise launch Firefox headless in the background (one bash call):

   ```bash
   nohup ~/.local/bin/browse firefox --dedicated --headless --app <FIREFOX_BIN> > /tmp/browse-ff.log 2>&1 &
   sleep 20
   ```

3. Call `browse_status` again and confirm `connected: true` with Firefox listed.
   If it failed, read `/tmp/browse-ff.log` before retrying. Do not launch twice.

## Research workflow

1. `browse_navigate` to the target URL (prefer direct source URLs; for search
   tasks, navigate to a search engine such as DuckDuckGo HTML and click results
   like a human). Note the returned `tab` id and pass it to every later call.
2. `browse_snapshot` first — cheapest way to read the page. Use `find` to locate text.
3. Interact with the page using snapshot refs: `browse_click`, `browse_fill`,
   `browse_type`, `browse_press`, `browse_scroll`, `browse_wait_for` (text/URL).
4. Long pages: snapshot may omit "visible text blocks" — read them with
   `browse_eval`: `document.body.innerText.slice(start, end)` in chunks.
5. PDFs: navigate to the PDF, wait a few seconds, then extract text with
   `browse_eval` `document.body.innerText` (search within it for the needed part).
   Scanned/image PDFs have no text layer — use `browse_screenshot` and read visually.
6. Photos/images/charts: `browse_screenshot` (element ref or region when possible;
   full-page only when truly needed — it costs tokens and RAM).
7. Cloudflare: managed challenges usually pass automatically — `browse_wait_for`
   the expected page text (allow 5–15 s). If an interactive checkbox/captcha wall
   appears, switch to headed mode (next section) and let the user click it on the
   phone screen. Do NOT loop-retry. In headless-only situations take a screenshot
   as evidence, report the wall, and move on to an alternate source.
8. Answer with findings **and source URLs**. Prefer primary sources over summaries.

## Headed mode: manual login, 2FA, captcha/approval handoff (Termux:X11)

Use headed mode ONLY when a human step is required and the user is present at the
phone: password login, 2FA/passkey/approval windows, interactive captcha/Turnstile
checkboxes, payment confirmations. Headed = heavier RAM than headless; disconnect
afterwards like headless.

User-side prerequisite (once, in the Termux native shell — NOT inside proot;
inside proot the fake-root is refused by Termux package tools):

```bash
pkg install termux-x11
termux-x11 :0 &
```

Also install the Termux:X11 Android app (F-Droid: `com.termux.x11`, or GitHub
releases of termux/termux-x11 — arm64 APK). This starts the X server (socket
`$PREFIX/tmp/.X11-unix/X0`, i.e. `/data/data/com.termux/files/usr/tmp/.X11-unix/X0`
from inside proot) and opens the display app on the phone. Leave it running.

Agent-side launch (inside proot — bridge the socket, then launch headed):

```bash
mkdir -p /tmp/.X11-unix
ln -sf /data/data/com.termux/files/usr/tmp/.X11-unix/X0 /tmp/.X11-unix/X0
DISPLAY=:0 nohup ~/.local/bin/browse firefox --dedicated --app <FIREFOX_BIN> > /tmp/browse-ff-headed.log 2>&1 &
sleep 20
```

Verify with `browse_status`, then navigate. The Firefox window appears inside
the Termux:X11 app on the phone screen.

Handoff protocol:

1. Navigate/snapshot as usual until a human step is needed.
2. Tell the user exactly what to do on the X11 screen ("click the Verify checkbox",
   "type your password and press login"), then WAIT for the user to say done.
   Agent coordinate clicks on captcha checkboxes do NOT work (tested: Cloudflare
   rejects synthetic clicks; the user's real tap passed verification).
3. After the user confirms, verify with snapshot/eval and continue the task.
4. Idle tabs auto-close after a few minutes — reopen the tab if it vanished.
5. Some hard walls ("Just a moment...") fail even headed and can disconnect
   Firefox entirely — do not retry-loop; report and use an alternate source.

Security rules (non-negotiable):

- The user NEVER pastes passwords or 2FA codes into chat. They type directly into
  the Firefox window on the phone screen.
- The agent never reads, screenshots, or fills password fields, and never asks
  for credentials. Login cookies stay inside the dedicated Firefox profile.
- Never publish relay addresses, pairing codes, tokens, or private paths in
  shared skill copies — generalize them (this file is the public template).

## Cleanup (end of every research task)

1. Close research tabs (`browse_tabs` close).
2. Disconnect Firefox: `~/.local/bin/browse disconnect firefox`.
3. Mention in the reply that the browser was opened for the research and closed
   afterwards to save device resources (one short line, not a lecture).

## Anti-patterns

- Retrying the proot Chrome binary, or trying to install Chrome extensions into
  the Android Chrome app (it supports no desktop extensions).
- Using plain websearch/webfetch as the research method.
- Leaving Firefox running after the task, or stacking many tabs/full-page screenshots.
- Launching Firefox when `browse_status` already shows it connected.
- Loop-retrying a Cloudflare/captcha wall, or clicking captcha checkboxes
  synthetically instead of handing off to the user in headed mode.
