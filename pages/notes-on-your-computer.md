---
title: Notes on your computer
summary: Keep your notes on your own Mac or Linux computer, so your AI apps save and read them there.
page_level: public
topics: [computer, memory, notes, account]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/notes-on-your-computer/
  - sethshoultes/ai-with-me-dev#92
  - sethshoultes/ai-with-me-dev#371
  - sethshoultes/ai-with-me-cloud:connector/README.md
  - https://www.npmjs.com/package/ai-with-me
reviewed: 2026-12-09
status: current
---

# Notes on your computer

Your notes can live on your own Mac or Linux computer. Your AI apps save and read them there. If your computer is off when a note is saved, the note waits and arrives when it's back.

## What you need

A Mac or Linux computer with Node 22.13 or later. Node is a free program that runs small tools like this one. To see if you have it, open a terminal and type `node --version`. If it shows v22.13 or a higher number, you're set. If it says command not found, or shows a lower number, install it free from [nodejs.org](https://nodejs.org).

A terminal is a window where you type a line and press Return. On a Mac, open Terminal: it's in Applications, in the Utilities folder. Every line below goes in that window. Type it exactly, then press Return.

## Pair your computer

Pairing tells your account which computer is yours.

1. In a terminal, type this and press Return. (`npx` fetches a small program called `ai-with-me` and runs it.) It gives your computer a short code. It also shows two fingerprints: short strings of letters and numbers that work like a name tag for your computer.

   ```
   npx ai-with-me pair
   ```

2. Sign in at [mcp.ai-with-me.com/account](https://mcp.ai-with-me.com/account), and on Home, in Your computers, type the code under Add a computer.
3. The terminal asks you to check that both fingerprints match. If they do, it's your computer.

To see whether this computer is paired, and its key fingerprint, type this any time:

```
npx ai-with-me status
```

## Keep it running

This makes the program start by itself every time you log in, so your notes are ready, and it keeps itself up to date. Pair your computer first, then type:

```
npx ai-with-me service install
```

## Remove it

To stop it from starting on its own and take away what that line set up, type:

```
npx ai-with-me service remove
```

Your notes and keys stay where they are, in case you come back. A key is a long secret that belongs to this computer. Yours live here:

- **Mac:** `~/Library/Application Support/AI With Me`
- **Linux:** usually `~/.config/ai-with-me`

## When your computer is off

Notes saved while your computer is off wait for it, locked so only your computer can read them. When it's back, they arrive.

That's it. Your notes stay on your computer, and your AI apps find them.

To connect Claude Code, Codex, Cursor or VS Code to AI With Me with one line, see [Add AI With Me from a terminal](add-it-to-an-app.md). The program lives on npm, at [npmjs.com/package/ai-with-me](https://www.npmjs.com/package/ai-with-me).
