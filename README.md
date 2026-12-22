# Session Deck - Releases

Download page for **Session Deck**, a Windows desktop app that puts every
Claude Code login and Codex in one window. Hand out tasks to several agents,
see which one needs you, review what changed, and find and resume any past
conversation across all your projects.

Built by Dakota Analytics. This repository hosts installers only; the source
lives in a separate internal repository. Free to use, for anyone.

> **Not an Anthropic product.** Session Deck is an independent tool made
> by Dakota Analytics. It is not affiliated with, endorsed by, or sponsored by
> Anthropic. "Claude" is a trademark of Anthropic PBC. See
> [LICENSE](LICENSE).

## Download

Get the latest build from the [**Releases**](../../releases/latest) page.

New here? Read the [full guide (PDF)](https://github.com/DakotaDataEng/claude-session-deck-release/releases/download/v0.10.0/Session-Deck-overview.pdf): setup, every feature with
screenshots, and common questions. Feature list: [what it does](#what-it-does).

| File | Use it when |
|---|---|
| `Claude.Session.Deck_x.y.z_x64-setup.exe` | **Start here.** Normal install, per-user, no admin rights. About 3 MB. |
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
- [Claude Code](https://claude.com/download) or Codex, installed, on your
  `PATH`, and signed in, if you want to start or resume conversations. Without
  them you can still browse, search, and read your history. They are separate
  products with their own accounts, and are not bundled here.

## What it does

The [full guide](https://github.com/DakotaDataEng/claude-session-deck-release/releases/download/v0.10.0/Session-Deck-overview.pdf)
shows every feature with screenshots. In short:

### Hand out work and know who needs you

- **Hand over a task** (Ctrl+Shift+T). Write what you want done and tick one or
  more projects. Each gets its own Claude Code or Codex terminal with the task
  typed in and sent. Start from a template, such as reviewing a pull request,
  and save your own.
- **Needs you and Done.** A terminal waiting for an answer is marked
  **Needs you**, with its question on show. One that finishes while you are
  elsewhere is marked **Done**. Ctrl+. jumps to the next one. In another app,
  a Windows notification names the conversation, and coming back brings its
  terminal forward.
- **The Deck** (Ctrl+Shift+D) puts every terminal on screen in a grid, each
  named after its conversation and marked Working, Needs you, Done or Idle.
  Drag tiles and dividers to arrange them.
- **Check what changed.** When an agent goes quiet, a bar shows the files and
  lines changed, the commits, and the pull request with its checks. Click the
  files for the diff, then mark it Reviewed.

### Find any conversation

- **Claude Code and Codex together.** Work, client and personal logins in one
  list across every project, each login in its own colour. Codex desktop chats
  saved on your machine are there too.
- **Search by a phrase** (Ctrl+F). Matches what you or the assistant wrote, as
  well as titles, project names, folders, branches and models.
- **Resume in one click.** The conversation opens in a real terminal inside the
  app, in the folder and login it started in. No ids to copy.
- **Keep conversations past 30 days.** Claude Code deletes old conversations
  after 30 days by default. Session Deck keeps its own copy, and can raise the
  limit to a year or forever. Claude Code only.
- **Name and star the good ones.** Conversations go by Claude's own title or by
  what you asked for, and you can rename any of them. Stars collect in
  Favorites, and Jump back in lists your ten most recent.

### Work in the terminals

- **Show an agent what you see.** Paste a screenshot with Ctrl+V, or drop a
  file on a terminal to type its path. Paste as text file hands over a long
  text as a file.
- **Minimize, reorder or stop.** A minimized agent keeps working. Drag tabs into
  order. Stop and Close all ask first.
- **Keep /btw answers.** Session Deck keeps them with the conversation and lists
  any side chats you forked from it. Claude Code only.
- **Full Access, when you choose it.** Start or resume an agent without
  permission prompts. It asks you to confirm every time, and the terminal is
  clearly marked.
- **The keys you know.** Shift+Enter starts a new line, Ctrl+C copies a
  selection or interrupts when nothing is selected, and Ctrl+A selects all.
  Copy command gives you the exact line to resume a conversation in your own
  terminal.
- **Update without losing your place.** Updates wait while terminals are open.
  Install one anyway and your Claude Code terminals reopen on the same
  conversations.

### Files, logins and the rest

- **Read and edit files in the app.** Markdown and HTML open beside a live
  preview, code is highlighted, and PDFs and images open as they are. Ctrl+P
  jumps to any file. Opened from a conversation, it lists the files that
  conversation changed first.
- **Reach anything by typing.** Ctrl+Shift+P opens one box for every command,
  project, theme and recent conversation.
- **Keep work and personal apart.** Add each login once, with its own name and
  colour, or create a new one and sign in from the app. Filter to one login, or
  hide it.
- **Tidy the project list.** Pin the projects you use, hide the ones you do not,
  and sort by name, date or count. Focus mode (Ctrl+Shift+F) hides everything
  but your work.
- **Pick a look.** Eight themes, six accent colours and an interface size from
  85% to 140%, following Windows between light and dark.
- **Library and Stats.** Every skill, agent and MCP server across your logins
  and projects, and your sessions, messages, tokens, models and busiest
  projects.
- **Feedback from the app.** Send an idea, a problem or a question, follow it
  under Yours, and vote on the ideas others sent.

## New to Session Deck?

The [full guide (PDF)](https://github.com/DakotaDataEng/claude-session-deck-release/releases/download/v0.10.0/Session-Deck-overview.pdf)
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
