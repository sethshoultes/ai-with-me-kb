---
title: Saving notes by WhatsApp
summary: A WhatsApp number you'll be able to text to save a note or look one up. It's decided and being built, and it isn't available yet.
page_level: public
topics: [whatsapp, memory, notes, connections]
sources:
  - sethshoultes/ai-with-me-dev#194
  - sethshoultes/ai-with-me-dev#200
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-06-whatsapp-design.md@3786f715e8730d5e53004bc763bcca7bdfe9d310
reviewed: 2026-12-06
status: current
---

# Saving notes by WhatsApp

**This isn't available yet.** It's decided, and we're building it. This page says what it will do, and it will say when you can use it.

You're out, you think of something worth keeping, and your AI app isn't open. You'll be able to text it to AI With Me on WhatsApp, and it lands in your memory with your other notes. Next time you ask your AI app, it can find it.

## What it is

AI With Me will have one WhatsApp number of its own, a new number just for this. You link it to your AI With Me account once. After that, you use it from your normal WhatsApp. You don't need a business account or anything else on your side.

It's a notes number, not a chat with an AI. Nothing on WhatsApp writes back to you as an AI. The AI stays in the apps you already use, and they read the same notes.

## How it will work

1. On your account page, under Your AI apps, press **Connect WhatsApp**. You get a one-time code and an "Open WhatsApp" link that fills in the message for you.
2. Send that message from your own WhatsApp. That links your WhatsApp to your account.
3. From then on, in that chat:
   - **any text** is saved as a note;
   - **a question mark, then some words,** looks up your notes and sends back the best few;
   - **HELP** tells you the commands and how to reach a person;
   - **STOP** unlinks your WhatsApp.

It won't reply to every note you save. It stays quiet, and you get a daily summary instead. How that summary reaches you is being decided.

## Public notes only

WhatsApp saves and reads only your Public notes, never your Private ones. Two reasons. A reply can show up in a notification on your locked phone. And WhatsApp's business service, run by Meta, reads each message on its way to us and keeps it for up to 30 days.

## Your privacy

- We keep the notes in your memory, like any other note. They're marked as coming from WhatsApp.
- We don't keep your phone number, a log of your messages, or any message text outside the note itself.
- To stop, send STOP, or press Disconnect next to WhatsApp on your account page. Your notes stay.

## Not in the first version

- An AI answering you on WhatsApp.
- Private notes, or forgetting a note by message.
- Voice notes and images.
- Reminders.
- Saving to the notes on your own WordPress site. It starts with notes kept in your ai-with-me.com account.

## Still being decided

- When it opens.
- How the daily summary works.
- Which plans include it.
