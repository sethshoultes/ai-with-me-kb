---
title: Notes on your computer
summary: Keep your AI With Me notes on your own Mac or Linux computer, and notes saved while it's off wait safely until it's back.
page_level: public
topics: [computer, memory, notes, account]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/notes-on-your-computer/
  - sethshoultes/ai-with-me-dev#92
  - https://registry.npmjs.org/ai-with-me
reviewed: 2026-12-07
status: under review
---

# Notes on your computer

**Not available yet.** This needs the `ai-with-me` command on npm, and it isn't published yet, so `npx ai-with-me pair` fails today. Keep your notes in a private GitHub repository for now. This page says how it will work, and it changes when the command is out (sethshoultes/ai-with-me-dev#92).

You can keep your notes on your own Mac or Linux computer. If it's off when your AI app saves a note, the note waits and arrives when the computer is back.

## What you need

A Mac or a Linux computer with Node 22.13 or later. Node is a free program that runs tools like this one. Windows isn't supported yet.

## Set it up

1. In a terminal, run this. It shows a code:

   ```
   npx ai-with-me pair
   ```

2. Sign in at [mcp.ai-with-me.com](https://mcp.ai-with-me.com/account), open the Computers tab, and type the code under Add a computer.
3. To keep it running, and up to date on its own, run this:

   ```
   npx ai-with-me service install
   ```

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
