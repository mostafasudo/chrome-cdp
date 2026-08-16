---
name: chrome-cdp
description: Control the user's already-open local Chrome, Chromium, Brave, or Edge browser through Chrome DevTools Protocol (CDP). Use this for ANY activity that involves Chrome or a Chrome-family browser — opening, launching, or using Chrome; browsing the web, visiting or opening a URL, navigating, reloading, or going back/forward; clicking, typing, scrolling, filling forms, uploading files; taking screenshots; reading page HTML or text, accessibility snapshots, or inspecting the DOM; reading console logs, network requests, and network timing; scraping pages; debugging, testing, automating, or QA-ing a site; checking or validating a page against the user's real, authenticated, logged-in live browser session — from any project or chat.
metadata:
  short-description: Control the live local browser through CDP
---

# Chrome CDP

Use this skill when browser access should happen in the user's live local browser rather than a separate automated browser. The device-level command is:

```bash
chrome-cdp <command> [args]
```

`cdp` is also installed as a shorter alias.

## Prerequisites

- Chrome, Chromium, Brave, or Edge must already be running with remote debugging enabled at `chrome://inspect/#remote-debugging`.
- Node.js 22+ is required.
- If auto-detection cannot find Chrome's `DevToolsActivePort`, set `CDP_PORT_FILE` to the full file path.
- If Chrome exposes CDP on a different host, set `CDP_HOST`.

## Workflow

1. Run `chrome-cdp list` to see open tabs and target prefixes.
2. Use the shortest unique target prefix shown by `list`.
3. Prefer `chrome-cdp snap <target>` for visible text and page structure.
4. Use `chrome-cdp shot <target> [file]` for screenshots.
5. Use `chrome-cdp click`, `clickxy`, `type`, `nav`, `html`, `eval`, `net`, or `evalraw` as needed.
6. Do not run `chrome-cdp stop` unless you intentionally want to close the shared debugging daemon.

The CLI keeps one shared browser-level debugging daemon alive and reuses attached tab sessions. The first attach may trigger Chrome's "Allow remote debugging?" prompt. Later commands should reuse the same browser connection and avoid repeated prompts.

## Commands

```bash
chrome-cdp list
chrome-cdp snap    <target>
chrome-cdp shot    <target> [file]
chrome-cdp html    <target> [".selector"]
chrome-cdp eval    <target> "expression"
chrome-cdp nav     <target> https://example.com
chrome-cdp net     <target>
chrome-cdp click   <target> ".selector"
chrome-cdp clickxy <target> <x> <y>
chrome-cdp type    <target> "text"
chrome-cdp loadall <target> ".selector" [ms]
chrome-cdp evalraw <target> <method> [json]
chrome-cdp open    [url]
chrome-cdp stop    [target]
```

`clickxy` takes CSS pixel coordinates, not screenshot image pixels. `shot` prints the device pixel ratio and a conversion example.

## Bundled Script

The implementation lives alongside this file, at `scripts/cdp.mjs` in the skill directory. If the
`chrome-cdp` command is not on `PATH`, invoke it directly:

```bash
node <skill-dir>/scripts/cdp.mjs <command> [args]
```

Runtime files live in `$XDG_RUNTIME_DIR/cdp` when available, otherwise `~/.cache/cdp` on macOS/Linux or `%LOCALAPPDATA%/cdp` on Windows.
