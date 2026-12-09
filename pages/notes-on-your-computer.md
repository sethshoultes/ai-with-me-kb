---
title: Notes on your computer
summary: Keep your notes on your own Mac or Linux computer, and add AI With Me to Claude Code, Codex, Cursor or VS Code with one command.
page_level: public
topics: [computer, memory, notes, account, install, connect]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/notes-on-your-computer/
  - sethshoultes/ai-with-me-dev#92
  - sethshoultes/ai-with-me-dev#371
  - sethshoultes/ai-with-me-cloud:connector/README.md
  - https://www.npmjs.com/package/ai-with-me
  - https://registry.npmjs.org/ai-with-me
reviewed: 2026-12-09
status: current
---

# Notes on your computer

You can keep your notes on your own Mac or Linux computer. If it's off when your AI app saves a note, the note waits and arrives when the computer is back.

The same small program, called `ai-with-me`, can also add AI With Me to Claude Code, Codex, Cursor or VS Code with one command. You get both from one place: the [`ai-with-me` page on npm](https://www.npmjs.com/package/ai-with-me).

## What you need

A Mac or a Linux computer with Node 22.13 or later. Node is a free program that runs tools like this one. Windows isn't supported yet.

Every command below goes in a terminal, the window where you type commands.

## Add AI With Me to an app

Pick your app and run its line:

```
npx ai-with-me install claude-code
npx ai-with-me install codex
npx ai-with-me install cursor
npx ai-with-me install vscode
```

- It points the app at AI With Me, at `https://mcp.ai-with-me.com`. The first time the app uses AI With Me, it asks you to sign in.
- **Cursor:** it shows you the entry it would add to `~/.cursor/mcp.json`, and writes it only if you say yes. Your other servers stay as they are.
- **Want to look first?** Add `--dry-run` to any of them. It shows what it would do and changes nothing.
- **Using your WordPress site with the AI With Me plugin?** Add `--site` and your site's address, so the app connects to your site instead:

  ```
  npx ai-with-me install claude-code --site https://your-site
  ```

- **The app isn't installed?** It tells you so and changes nothing. For Claude Code, the message points you to `npm install -g @anthropic-ai/claude-code`.

For the steps in each app by hand, see [Connecting each app](connecting-each-app.md).

## Keep your notes on this computer

1. In a terminal, run this. It shows a code and two fingerprints, a signing key and a sealing key:

   ```
   npx ai-with-me pair
   ```

2. Sign in at [mcp.ai-with-me.com/account](https://mcp.ai-with-me.com/account), open the Computers tab, and type the code under Add a computer.
3. Check that both fingerprints there match the two in your terminal.
4. To see whether this computer is paired, and its key fingerprint, run this any time:

   ```
   npx ai-with-me status
   ```

## Keep it running

To run it in the background from the moment you log in, with updates that are signed and checked, run this:

```
npx ai-with-me service install
```

Pair the computer first. This needs it.

## Remove it

To stop the background service and delete what `service install` wrote, run this:

```
npx ai-with-me service remove
```

Your notes, keys and logs stay. The keys live here:

- **Mac:** `~/Library/Application Support/AI With Me`
- **Linux:** `$XDG_CONFIG_HOME/ai-with-me`, or `~/.config/ai-with-me` if that isn't set

`npx ai-with-me --help` lists every command.

## When your computer is off

Notes you save or forget while your computer is offline wait for it, locked so only your computer can read them. Up to 200 can wait, for up to 30 days. When it's back, they arrive oldest first.

- While a note is on its way, your AI app is told so, and won't find it until it lands.
- If one never arrives, your AI app tells you once, so you can save it again.
- If too many are waiting, a new save fails and says so.

## Updates

- Version 0.1.2 reads all your notes at once quickly, which makes an [import](importing-notes.md) fast.
- Running as a service, it checks for an update a minute after it starts, then once a day.
- Every update is signed and checked before it's installed.
- If a new version fails to start three times, it goes back to the one that worked and skips that version.
