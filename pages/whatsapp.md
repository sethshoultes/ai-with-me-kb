---
title: Saving notes by WhatsApp
summary: Texting AI With Me's WhatsApp number to save a note or look one up. The code is deployed; it needs a WhatsApp business number from Meta, which isn't connected, so there's no number to text yet.
page_level: public
topics: [whatsapp, memory, notes, connections]
sources:
  - sethshoultes/ai-with-me-dev#194
  - sethshoultes/ai-with-me-dev#200
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-06-whatsapp-design.md@3786f715e8730d5e53004bc763bcca7bdfe9d310
  - sethshoultes/ai-with-me-cloud:src/whatsapp.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/pages.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/whatsapp.ts@cde8af0
  - sethshoultes/ai-with-me-cloud:src/caps.ts@cde8af0
  - sethshoultes/ai-with-me-cloud:src/router.ts@cde8af0
  - sethshoultes/ai-with-me-cloud:wrangler.toml@cde8af0
  - https://mcp.ai-with-me.com/whatsapp/webhook (the deployed Worker, read 2026-12-07: answers as an unknown path)
reviewed: 2026-12-07
status: current
---

# Saving notes by WhatsApp

**There's no number to text yet.** The WhatsApp code is deployed. It needs a WhatsApp business number from Meta, and none is connected, so the WhatsApp box doesn't show on your account page and there's nothing to connect.

## What it does

You're out, you think of something worth keeping, and your AI app isn't open. You text it to AI With Me's own WhatsApp number, and it lands in your memory with your other notes. Next time you ask your AI app, it can find it.

It's a notes number, not a chat with an AI. Nothing on WhatsApp writes back to you as an AI. The AI stays in the apps you already use, and they read the same notes.

Once your WhatsApp is linked to your account, in that chat:

- **any text** is saved as a note;
- **a question mark, then some words,** looks up your notes;
- **UNDO** forgets the last note you saved there;
- **HELP** says how it works and how to reach a person;
- **STOP** unlinks your WhatsApp.

It doesn't reply to every note. It stays quiet, and sends you a daily count of the notes it saved instead.

It's on every plan. Each save or lookup counts toward your plan's daily uses, and a WhatsApp chat has 300 saves and lookups a month. When a limit stops a note, up to 10 such notes a day (UTC) are still saved, so a note from your phone isn't lost; lookups stop at the limit.

## Public notes only

WhatsApp saves and reads only your Public notes. Public notes are the ones any of your own AI apps can see, never the internet. It never touches your Private notes, for two reasons: a reply can show on your locked phone, and Meta's servers read every message on its way to us.

## Your privacy

- Each note is kept in your memory like any other, marked as from WhatsApp.
- We don't keep your phone number or the text of your messages anywhere else.
- To stop, send STOP, or disconnect WhatsApp under **Your AI apps** on your account page. Your notes stay.

