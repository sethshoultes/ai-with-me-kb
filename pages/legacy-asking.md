---
title: Asking about someone's Legacy
summary: If someone named you in their Legacy, here is how to ask about their kept notes once asking is open: connect your AI app, sign in with the address the email came to, ask one question at a time.
page_level: public
topics: [memory, legacy, privacy]
sources:
  - sethshoultes/ai-with-me-dev#431
  - sethshoultes/ai-with-me-cloud:src/legacy-ask.ts
  - sethshoultes/ai-with-me-cloud:tools/legacy.tools.json
  - sethshoultes/ai-with-me-cloud:src/pages.ts
  - sethshoultes/ai-with-me-cloud:src/mail.ts
  - sethshoultes/ai-with-me-cloud:src/mcp.ts
reviewed: 2026-12-18
status: current
---

# Asking about someone's Legacy

Someone named you in their AI With Me Legacy. That means they chose some of their notes to be asked about, and you may ask. This page is for you. When asking opens, we email you to say so. Until then there is nothing to ask, and nothing of theirs is shared. To see how a person sets this up, read [Legacy: what you keep and who may ask](legacy.md).

## How to ask

1. **Connect your own AI app** to AI With Me at `https://mcp.ai-with-me.com/legacy`. Use an app you chat with, like Claude or ChatGPT. Automations, a ChatGPT GPT, Shortcuts and WhatsApp can't ask. See [Connecting each app](connecting-each-app.md) for where your app takes a connector address.
2. **Sign in with the address the email came to.** That's the address they named. The Allow screen asks "Let (your app) ask about notes people kept for you?" and says what the app may do: "It can ask one question at a time about the notes of anyone who named you, once asking has opened. It can't read, change or list anything else in your account."
3. **Ask one question at a time,** about one person, by their email address. For example: **"Using AI With Me Legacy, ask what sam@example.com thought about planting tomatoes."** Never put a key or a password in a question. AI With Me doesn't save what you send. It goes to an outside AI service only to find the answer.

Only when someone asks, your question and their kept notes go to an outside service, Ollama Cloud, to find the answer. What you see is only their own words, quoted and dated.

## What each answer means

- **Their own words.** One or more quotes. Each is whole sentences from a note they kept, with the day they wrote it (in UTC) and the note's id. No one has added to them or spoken for them. A "…" means the note goes on. Your app should show them as written.
- **A whole note, or "Drawn from a longer note they kept."** When a note has more than one heading, a part of it could be read under the wrong one, so it is never cut. A note of up to 1,200 characters is quoted whole. A longer one gives only this line, with its day and id, and none of its words.
- **"They didn't write about that in the notes they kept."** Their kept notes don't cover it.
- **"Legacy didn't find an answer. It can't look in every note they kept."** Some of their notes weren't searched. For example, they hadn't read and approved a note, or they changed it afterwards. It may touch money, accounts, logins or legal matters. Or they kept more than Legacy can search for one question. It doesn't mean the answer is in those notes.
- **"That touches money, accounts, logins or legal matters, so Legacy doesn't answer it."** You get this when Legacy spots one of those subjects, whatever they wrote about it. It doesn't spot every one.
- **"Legacy can't answer right now. Please try again later."** It's busy, or you've reached a limit. You can ask about 10 questions a day about one person.
- **"Their notes can't be reached right now. Try again later."** Their notes are kept somewhere that isn't answering, like a computer that's switched off.
- **"There's nothing to ask about for that address."** It goes on: "Check that you typed it correctly and that you signed in with the address our email came to. If someone named you, we'll email you when asking opens." This is the same answer whatever the reason: they didn't name you, asking isn't open, they closed it, or there's no such Legacy.

## Good to know

- **Asking can close.** If asking opened after a report of their death and the person signs in to their own account, the report is cancelled and asking closes again. The person can also turn Legacy off at any time, which closes it straight away.
- **Your app gets only the ask.** It can't read, change or list their notes, or anything of yours.
- **Asking is limited:** 30 calls an hour for each connection, about 10 questions a day by one person about one person, and 40 a day about one person from everyone.
