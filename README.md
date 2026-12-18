# Claude Session Deck - Releases

Download page for **Claude Session Deck**, a Windows desktop app that lets you
browse, search, and resume every local Claude Code session across all your
projects, from one place.

Built by Dakota Analytics. This repository hosts installers only; the source
lives in a separate internal repository. Free to use, for anyone.

> **Not an Anthropic product.** Claude Session Deck is an independent tool made
> by Dakota Analytics. It is not affiliated with, endorsed by, or sponsored by
> Anthropic. "Claude" is a trademark of Anthropic PBC. See
> [LICENSE](LICENSE).

## Download

Get the latest build from the [**Releases**](../../releases/latest) page.

Full feature list: [what it does](#what-it-does).

| File | Use it when |
|---|---|
| `Claude.Session.Deck_x.y.z_x64-setup.exe` | **Start here.** Normal install, per-user, no admin rights. About 2.6 MB. |
| `Claude.Session.Deck_x.y.z_x64_en-US.msi` | Managed deployment through Intune or Group Policy. |
| `claude-session-deck-portable.exe` | No install at all. Run it from anywhere, including a USB stick. |

### First run

Windows SmartScreen will warn you, because the build is not code-signed yet.
Choose **More info**, then **Run anyway**. Only do this for installers you
obtained from this page.

### Requirements

- Windows 10 or 11, 64-bit
- [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/), already
  present on Windows 11 and most Windows 10 machines. The installer fetches it
  if it is missing.
- [Claude Code](https://claude.com/download), installed, on your `PATH`, and
  signed in, if you want the Resume and New buttons to work. Without it you can
  still browse, search, and read your history. Claude Code is a separate
  product with its own account, and is not bundled here.

## What it does

### Find any conversation

- **Every session, every profile in one list.** Merges all your Claude config
  roots (`.claude`, `.claude-work`, `CLAUDE_CONFIG_DIR`, and any you add)
  instead of showing only the folder you happen to be in. Grouped by project,
  with counts and last-activity times.
- **Search across everything at once:** title, first and last message, project
  name and path, git branch, model, and session id. Live match count, one-click
  clear, Escape to reset.
- **Readable titles.** Raw first messages are often tool output or a wall of
  markdown; titles are condensed to the first meaningful sentence.
- **Star your favorites** so the conversations that matter are one click away,
  instead of scrolling a hundred rows to find the good one.
- **Rename any session** to something you will recognise later. Your original
  transcripts are never modified.

### Read it properly

- Full transcript with colour-coded roles, per-message model and timestamp, and
  tool calls dimmed so they do not drown out the conversation
- Header showing project path, git branch, message count, token usage, profile,
  and session id

### Get back to work

- **Resume in place.** Opens a real terminal inside the app running
  `claude --resume` in that session's own directory. No copying ids.
- **Start a new session** in the selected project, or any folder you pick, under
  whichever profile you choose.
- **Several terminals at once,** as tabs. They keep running while you browse
  elsewhere.
- **Dock it where you want:** right-hand side or along the bottom, drag to
  resize, collapse to a rail when you need the space.
- **Windows keyboard behaviour:** Ctrl+V pastes, Ctrl+A selects, Ctrl+C copies a
  selection. **Drop a file on the terminal** and its full path is typed for you,
  so you can hand Claude Code an exact file.

### Browse the files

- **Syntax highlighting** for SQL, YAML, Python, TypeScript, JavaScript, Rust,
  Go, Java, C, C++, C#, Ruby, shell, PowerShell, JSON, TOML, XML, HTML, CSS,
  Dockerfile, and Markdown, following your theme
- **Rendered previews** for Markdown, PDF, HTML, and images, with a full-screen
  view
- Reachable from any session in one click, or on its own from the top bar

### See what you have configured

- **Library** of every skill, agent, and MCP server across your profiles and
  projects, gathered from `skills/`, `agents/`, and `.mcp.json`
- Filter by type, search names and descriptions, and reveal any of them on disk

### Understand your usage

- Sessions, messages, total tokens with an input and output split, cache tokens
- 21-day activity chart, tokens by model, and your busiest projects

### Living with it

- Light, dark, and system themes, syntax colours included
- Layout remembered between runs: pane widths, dock size, and dock position
- Automatic signed updates, offered in a banner rather than installed behind
  your back

## New to Session Deck?

The [overview PDF](../../releases/download/v0.8.1/Session-Deck-overview.pdf)
covers every feature with screenshots, where it fits next to Claude desktop,
common questions, and who to ask.

## Questions people ask

**Do I need Claude desktop, or a new account?**
No. Session Deck uses the Claude Code and Codex already installed and signed in
on your machine. Claude desktop can stay installed next to it.

**I already use Claude desktop. Why would I want this too?**
Claude desktop's Code tab runs several sessions in parallel, with a terminal,
a diff view and a file editor built in. Session Deck covers the rest of the
day: every Claude Code login and Codex in one list, search through the full
text of everything said, conversations kept past Claude Code's 30-day cleanup,
and a notification naming the conversation when an agent is waiting on you.
Many people use both.

**Does it cost anything?**
Session Deck is free. Claude Code and Codex use the plans you already have.

**Does it upload my conversations?**
No. There is no telemetry and no account. It goes online for three things
only: checking this page for updates, reading pull request checks through your
own GitHub CLI, and sending feedback when you press **Send**.

**Does it change my transcripts?**
It reads them and keeps its own copy of Claude Code ones. It writes to a
login's folder only when you delete a conversation, resume an archived one,
create a login, or change how long Claude Code keeps conversations.

**Will it find the conversations I already have?**
Yes. The first time you open it, it lists every conversation in every Claude
Code and Codex login under your home folder, plus any folder you add.

**Can I use it with Codex?**
Yes. Codex conversations sit in the same list and search, and a new task can go
to Codex instead of Claude Code.

**Why does Windows warn me when I install it?**
The installer is not code-signed yet, so SmartScreen does not recognise it.
Choose **More info**, then **Run anyway**, and only for an installer from this
page.

**Is it an Anthropic product?**
No. See the note at the top of this page and [LICENSE](LICENSE).

## Privacy

The app runs entirely on your machine.

- It reads only your own `~/.claude*` and `~/.codex*` folders, any folder you
  add, and files you open yourself.
- Nothing is uploaded and there is **no telemetry**.
- It goes online for three things only: the update check described below,
  reading pull request checks through your own GitHub CLI, and sending
  feedback when you press **Send**.
- It has no account and no sign-in of its own.

Treat it as equivalent to filesystem access: anyone who can use your unlocked
machine can read your Claude Code history through it.

## Updates

Install once and the app keeps itself current. A few seconds after launch,
and every 4 hours after that, it checks this page for a newer version.

- By default a new version downloads in the background and installs after a
  15 second countdown, but never while a terminal is open, so a running session
  is not cut off. Turn off **Automatic updates** in Settings to be asked first
  instead.
- Every update is signed. The app verifies the signature against a key built
  into it and refuses anything that does not match, so a tampered download
  cannot be installed.
- To stop checking altogether, block the app's access to github.com. The
  check fails quietly and the app carries on.

You only need to download an installer by hand for your first install, or if
you skipped a long way behind.

## Problems and suggestions

The quickest way is from the app: on the **Help** tab, click **Feedback**,
choose **Idea**, **Problem** or **Question**, and press **Send**. No account or
sign-in is needed. Add your company email to get an email each time it moves
on, and follow it under **Yours**, with any reply from us.

Questions, or want a quick demo? Contact Prateek Kaushik at
prateek@dakotaanalytics.com, or send a message on Teams.

You can also open an [issue](../../issues). Please redact before posting: no
transcript contents, API keys, or client names in issues or screenshots.

## Licence

Free to use. See [LICENSE](LICENSE).

Open-source components included in the binary are listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
