---
title: Saving an email as a note
summary: Forward or cc an email to your own private Email in address, and AI With Me keeps it as a note your AI apps can find.
page_level: public
topics: [email, memory, notes, account]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/email-in/
reviewed: 2026-12-06
status: current
---

# Saving an email as a note

Someone sends you an email worth remembering. Forward it, or cc it, to your own private address, and AI With Me keeps it as a note your AI apps can find later.

## Turn it on

1. Sign in at [mcp.ai-with-me.com](https://mcp.ai-with-me.com/account) and open the Memory tab.
2. In the Email in box, press **Turn on Email in**.
3. Copy the address under Your Email in address. It starts with `me+` and ends in `@in.ai-with-me.com`. Keep it to yourself, like a phone number you only give friends.

## Send it an email

Forward an email to that address, or add it in To or Cc when you write one.

Only mail from the address you sign in with is saved, and only when your mail provider confirms it was really you. So use a provider that doesn't let others send as you.

These aren't saved:

- Bcc copies
- automated mail
- mail more than two days old
- repeats

Up to 50 emails a day are saved, each up to 256 KB. If you go over, one email tells you so.

## What's kept

The email's subject and text, up to 8,000 characters, become a note in your memory, wherever you keep your notes. The note starts with "Forwarded email, not written by you.", so your AI apps know the words are someone else's.

Attachments and the rest of the raw message are never kept. We read the email once to make the note. Apart from the note, nothing of it stays in our logs or database. Cloudflare, our mail host, keeps each email's sender, recipient and subject in its log for 31 days.

The Email in box shows when the last email was saved, and how many were refused in the last 30 days and why.

## A new address, or turn it off

- **If your address gets out,** press **New address**. The old one stops working at once.
- **To stop,** press **Turn off**. Your address stops working at once, and mail sent to it isn't saved. Turning Email in on again gives you a new address.
