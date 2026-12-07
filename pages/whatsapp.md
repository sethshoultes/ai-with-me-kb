---
title: Saving notes by WhatsApp
summary: A WhatsApp number you'll be able to text to save a note or look one up. It's built, but it isn't switched on yet; it waits on Meta's setup.
page_level: public
topics: [whatsapp, memory, notes, connections]
sources:
  - sethshoultes/ai-with-me-dev#194
  - sethshoultes/ai-with-me-dev#200
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-06-whatsapp-design.md@3786f715e8730d5e53004bc763bcca7bdfe9d310
  - sethshoultes/ai-with-me-cloud:src/whatsapp.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/pages.ts@a1b6c5d
reviewed: 2026-12-07
status: current
---

# Saving notes by WhatsApp

**This isn't switched on yet.** It's built, but it waits on WhatsApp's business setup with Meta. Until then there's nothing to connect, and the WhatsApp box doesn't show on your account page. This page will say when you can use it.

## What it will do

You're out, you think of something worth keeping, and your AI app isn't open. You'll text it to AI With Me's own WhatsApp number, and it lands in your memory with your other notes. Next time you ask your AI app, it can find it.

It's a notes number, not a chat with an AI. Nothing on WhatsApp writes back to you as an AI. The AI stays in the apps you already use, and they read the same notes.

Once your WhatsApp is linked to your account, in that chat:

- **any text** is saved as a note;
- **a question mark, then some words,** looks up your notes;
- **UNDO** forgets the last note you saved there;
- **HELP** says how it works and how to reach a person;
- **STOP** unlinks your WhatsApp.

It won't reply to every note. It stays quiet, and sends you a daily count of the notes it saved instead.

## Public notes only

WhatsApp saves and reads only your Public notes. Public notes are the ones any of your own AI apps can see, never the internet. It never touches your Private notes, for two reasons: a reply can show on your locked phone, and Meta's servers read every message on its way to us.

## Your privacy

- Each note is kept in your memory like any other, marked as from WhatsApp.
- We don't keep your phone number or the text of your messages anywhere else.
- To stop, send STOP, or disconnect WhatsApp under **AI apps** on your account page. Your notes stay.

## Still being decided

- When it switches on.
- Which plans include it.
