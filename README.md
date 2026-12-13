# Relay (beta)

> Relay is in beta. It works and is used every day, but things may still change between versions and some
> edges are rough. If something breaks, [open an issue](../../issues).

Relay runs Claude Code on your work while you do something else. You draw a pipeline in the app: what
starts it, what Claude does at each step, what it waits for, and where it goes next. Relay runs it in
the background and only comes back to you when something needs a person.

Start from the library: pick a pipeline, fill in the few settings it asks for, and it is yours to change.
For example:

- **Slack: what needs me.** Reads your Slack and puts what needs you in the Inbox.
- **Draft replies, send after I approve.** Drafts answers; nothing is sent until you approve it.
- **Pull requests waiting on me.** Lists the reviews people asked you for.
- **Build and ship tasks.** Takes the top task from your board, builds it, opens the pull requests and
  follows the review until every PR is approved. Add a merge or deploy step if you want it to do
  those too.

Or describe what you want in a sentence and let Claude build the pipeline, or start blank.

## See it in action

**[Watch the full demo (4.5 minutes, no sound)](https://vinodkumar2019.github.io/relay-app/media/relay-demo.webm)**: setup, live runs, the library, Build with
AI, the editor, the Inbox and Setup.

**First launch.** Setup checks this computer, shows how to fix what is missing, and adds a first pipeline.

![First launch setup](media/setup.gif)

**Start from the library.** Pick a pipeline and fill in only what it asks.

![The library](media/library.gif)

**Or describe it.** Claude drafts the steps and you review them before anything is created.

![Build with AI](media/build-with-ai.gif)

**Draw and change pipelines.** Here a "Run a command" step is added so the pipeline also merges and deploys.

![The editor](media/editor.gif)

**Make your own steps.** Wrap a Claude Code skill you already use, or write what Claude should do.

![New step](media/new-step.gif)

**Inbox.** Only what needs a person: a question to answer, a draft to approve, a note.

![The Inbox](media/inbox.gif)

**Setup.** Every setting in one place.

![Setup](media/setup-screen.gif)

## Download

Version 0.1.3. Click your system to download. Older versions are on the [Releases](../../releases) page.

| System | Download |
|---|---|
| macOS, Apple silicon (M1 and later) | [Relay-0.1.3-mac-arm64.dmg](../../releases/download/v0.1.3/Relay-0.1.3-mac-arm64.dmg) |
| macOS, Intel | [Relay-0.1.3-mac-x64.dmg](../../releases/download/v0.1.3/Relay-0.1.3-mac-x64.dmg) |
| Windows 10 and 11 (beta) | [Relay-0.1.3-win-x64.exe](../../releases/download/v0.1.3/Relay-0.1.3-win-x64.exe) |
| Ubuntu and Debian | [Relay-0.1.3-linux-amd64.deb](../../releases/download/v0.1.3/Relay-0.1.3-linux-amd64.deb) |
| Any Linux | [Relay-0.1.3-linux-x86_64.AppImage](../../releases/download/v0.1.3/Relay-0.1.3-linux-x86_64.AppImage) |

`SHA256SUMS.txt` on each release lists the checksums of every file.

## Install

**macOS.** Open the `.dmg` and drag Relay to Applications. If macOS says the app is damaged or from an
unidentified developer, the build is not signed yet. Run this once in Terminal, then open it again:

```
xattr -dr com.apple.quarantine /Applications/Relay.app
```

**Windows.** Run the `.exe`. If SmartScreen shows "Windows protected your PC", choose More info, then Run
anyway. Claude Code on Windows needs Git for Windows; install it first.

**Linux.** Either install the `.deb` (`sudo apt install ./Relay-*.deb`), or make the AppImage
executable (`chmod +x Relay-*.AppImage`) and run it.

## What you need

- [Claude Code](https://docs.claude.com/en/docs/claude-code), signed in. Runs use your own Claude plan.
- Whatever your pipelines use: connectors such as Slack or Gmail added in Claude Code with `/mcp`, and
  command-line tools or API keys you give them in Setup.
- Only for pipelines that ship code: git, the [GitHub CLI](https://cli.github.com) signed in with
  `gh auth login`, and a board for tasks (Linear, GitHub Projects or your own commands).

The first time you open the app it walks you through all of this and checks each connection.

## Good to know

- Relay runs in the background from the first time you open the app: at every login, whether the app is
  open or not. The app is only the window onto it. To run pipelines only while the app is open, turn off
  "Run pipelines in the background at login" in the tray menu.
- It starts in dry-run mode: it logs what it would do and changes nothing, until you switch to live in
  Setup.
- Your settings and run history are in `~/.relay` (on Windows, `%USERPROFILE%\.relay`).
- Problems and ideas: open an issue on this repo.

## Changes

What changed in each version is on the [Releases](../../releases) page.
