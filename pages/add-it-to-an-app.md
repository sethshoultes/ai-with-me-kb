---
title: Add AI With Me from a terminal
summary: One line in a terminal connects AI With Me to Claude Code, Codex, Cursor or VS Code, so you don't click through settings.
page_level: public
topics: [install, connect, apps, claude-code, codex, cursor, vscode]
sources:
  - sethshoultes/ai-with-me-dev#371
  - sethshoultes/ai-with-me-cloud:connector/README.md
  - https://www.npmjs.com/package/ai-with-me
reviewed: 2026-12-09
status: current
---

# Add AI With Me from a terminal

If you use Claude Code, Codex, Cursor or VS Code, one line connects it to AI With Me. You type the line for your app, press Return, and you're done with the settings.

## Before you start

You need a Mac or Linux computer with Node 22.13 or later. Node is a free program that runs small tools like this one. To see if you have it, open a terminal and type `node --version`. If it shows v22.13 or a higher number, you're set. If it says command not found, or shows a lower number, install it free from [nodejs.org](https://nodejs.org).

A terminal is a window where you type a line and press Return. On a Mac, open Terminal: it's in Applications, in the Utilities folder. Every line below goes in that window. Type it exactly, then press Return.

The lines start with `npx`. That fetches a small program called `ai-with-me` and runs it.

## Pick your app

Type the line for your app:

**Claude Code**

```
npx ai-with-me install claude-code
```

**Codex**

```
npx ai-with-me install codex
```

**Cursor**

```
npx ai-with-me install cursor
```

**VS Code**

```
npx ai-with-me install vscode
```

- The first time you use AI With Me in that app, it asks you to sign in.
- **Cursor:** it shows you what it will add to Cursor's settings, and waits for your yes. Anything already there stays.
- **Want to look first?** Add `--dry-run` to the end of the line. It shows what it would do, and doesn't do it:

  ```
  npx ai-with-me install claude-code --dry-run
  ```

- **Have a WordPress site with the AI With Me plugin?** Add `--site` and your site's address, and the app connects to your site instead:

  ```
  npx ai-with-me install claude-code --site https://your-site
  ```

  Use your own site's address in place of `https://your-site`.

- **Is the app on your computer?** If it isn't, the line tells you it couldn't find the app and changes nothing. Install the app, then type the line again.

To connect an app by hand instead, see [Connecting each app](connecting-each-app.md).

## Where the program lives

The `ai-with-me` program is on npm, where programs like it are shared. Its page there is [npmjs.com/package/ai-with-me](https://www.npmjs.com/package/ai-with-me). `npx ai-with-me --help` lists every command.

The same program can also keep your notes on your own computer. See [Notes on your computer](notes-on-your-computer.md).
