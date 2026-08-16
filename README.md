# chrome-cdp

An agent skill for driving your **already-open** local Chrome, Chromium, Brave, or Edge through the
Chrome DevTools Protocol — using your real, logged-in browser session instead of a separate
automated browser.

## Why

Most browser automation launches a fresh, empty browser. That loses every session you are already
signed into. This skill attaches to the browser you already have open, so an agent can check a page
behind a login, read a real dashboard, or reproduce a bug in the exact tab where it happens.

## Requirements

- Node.js 22+
- A Chrome-family browser running with remote debugging enabled (`chrome://inspect/#remote-debugging`)

## Install

Clone the repo, then point your agent at it:

```bash
git clone git@github.com:mostafasudo/chrome-cdp.git
```

Symlink `SKILL.md` (or the whole directory) into whichever agent skill directories you use — for
example `~/.claude/skills/`, `~/.codex/skills/`, or `~/.cursor/skills-cursor/`.

To get the `chrome-cdp` command on your `PATH`:

```bash
printf '#!/usr/bin/env zsh\nexec node %s/scripts/cdp.mjs "$@"\n' "$PWD" > ~/.local/bin/chrome-cdp
chmod +x ~/.local/bin/chrome-cdp
```

## Usage

```bash
chrome-cdp list                      # open tabs and their target prefixes
chrome-cdp snap    <target>          # visible text and page structure
chrome-cdp shot    <target> [file]   # screenshot
chrome-cdp html    <target> [".sel"] # markup
chrome-cdp eval    <target> "expr"   # evaluate JS
chrome-cdp nav     <target> <url>    # navigate
chrome-cdp net     <target>          # network requests
chrome-cdp click   <target> ".sel"
chrome-cdp clickxy <target> <x> <y>  # CSS pixels, not image pixels
chrome-cdp type    <target> "text"
chrome-cdp loadall <target> ".sel" [ms]
chrome-cdp evalraw <target> <method> [json]
chrome-cdp open    [url]
chrome-cdp stop    [target]          # closes the shared debugging daemon
```

Use the shortest unique target prefix that `list` prints.

## Configuration

| Variable | Purpose |
|---|---|
| `CDP_PORT_FILE` | Full path to Chrome's `DevToolsActivePort`, if auto-detection fails |
| `CDP_HOST` | Host to reach CDP on, if not the default |

Runtime files live in `$XDG_RUNTIME_DIR/cdp` when available, otherwise `~/.cache/cdp` on
macOS/Linux or `%LOCALAPPDATA%/cdp` on Windows.

## Notes

A single browser-level debugging daemon is kept alive and tab sessions are reused. The first attach
may trigger Chrome's "Allow remote debugging?" prompt; later commands should reuse the connection.
