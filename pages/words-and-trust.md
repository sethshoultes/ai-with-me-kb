---
title: Where your notes live, and what AI With Me keeps
summary: Where your notes are kept, what AI With Me holds about you, what stays behind when you forget or delete, and what each word on your account means.
page_level: public
topics: [account, words, trust, privacy, memory]
sources:
  - sethshoultes/ai-with-me-dev#238
  - sethshoultes/ai-with-me-cloud#441
  - sethshoultes/ai-with-me-cloud:AGENTS.md@4058aefd
  - sethshoultes/ai-with-me-cloud:src/pages.ts@4058aefd
  - sethshoultes/ai-with-me-cloud:src/lib/crypto.ts@4058aefd
  - sethshoultes/ai-with-me-cloud:src/oauth/levels.ts@4058aefd
  - sethshoultes/ai-with-me-cloud:src/stores/queue.ts@4058aefd
  - sethshoultes/ai-with-me-cloud:src/feedback.ts@4058aefd
  - sethshoultes/ai-with-me-cloud:src/decisions/stoplist.ts@4058aefd
  - sethshoultes/ai-with-me-cloud:src/decisions/ask.ts@4058aefd
  - sethshoultes/ai-with-me-cloud:src/oauth/fixed.ts@fd32be05
  - sethshoultes/ai-with-me-cloud:src/legacy-ask.ts@fd32be05
  - sethshoultes/ai-with-me-cloud:src/instant/notes.ts@6f39c988
  - sethshoultes/ai-with-me-cloud:src/instant/chain.ts@6f39c988
  - sethshoultes/ai-with-me-cloud:migrations/0017_mailin.sql@4058aefd
  - sethshoultes/ai-with-me-cloud:migrations/0021_billing.sql@4058aefd
  - sethshoultes/ai-with-me-cloud:migrations/0022_whatsapp.sql@4058aefd
  - sethshoultes/ai-with-me-cloud:migrations/0023_feedback.sql@4058aefd
  - sethshoultes/ai-with-me-cloud:migrations/0031_breadcrumbs.sql@4058aefd
reviewed: 2026-12-07
status: current
---

# Where your notes live, and what AI With Me keeps

Your notes live in your storage. That's your own private GitHub repo, or your WordPress site (through the WordPress plugin, where the hosted service isn't involved), or your own computer. You choose it, and you can change it. AI With Me carries each note between your AI app and your storage, and doesn't keep a copy (with the exceptions below).

That's nearly the whole story. The rest is below, plainly, so you can decide for yourself. Words like Public, memory link and Decisions are explained at the end, in "The words".

## What AI With Me holds, and what it doesn't

- **No copy of your notes.** A note passes through AI With Me for the one call that carries it, then it's gone.
- **Exception: a computer that's off.** If your computer is off when a note is saved, the note waits for up to 30 days, encrypted so that only that computer can open it.
- **Exception: things you chose to send us.** A feedback report keeps the words you sent, and a short excerpt for 90 days if you agreed to include one. A breadcrumb keeps the tip you agreed to share.
- **No GitHub token.** For each call, AI With Me asks GitHub for a key that works for one hour on your one repo. It uses the key, then forgets it.
- **A key for Google Drive,** once you can link it and if you do. It's encrypted, and it lets AI With Me ask Google for access when an app needs your notes. Unlinking Drive removes it.
- **Your email address,** encrypted, so you can sign in.
- **What a feature needs to work, only if you use it:** your Stripe customer id for a paid plan (never a card), your WhatsApp chat's id (encrypted) and, while you're linking it, the last 2 digits of its number, and your Email in address.
- **Our logs hold ids and counts only.** No line in them holds a note's words, your email address or a key.

## What leaves AI With Me

- **Your decisions go to Ollama Cloud only through Legacy, for now.** [Legacy](legacy.md) lets people you name ask about what you've kept, after you've died, or sooner if you choose. Once asking is open and one of them asks, their question goes to a model provider, Ollama Cloud, for the answer, with notes and decisions from the list you've read there. Legacy looks for words about money, credentials, logins and legal matters, and holds a question back when it finds one. It doesn't catch every such question, so some can still be sent. Your AI apps can't ask about your decisions yet. We're trying that on one test account.
- **Instant answers send some of your notes out, if you turn them on.** They let one of your AI apps ask a question and get an answer straight back from another AI model. They're off until you turn them on, on the **Conversations** tab of your account. The question and up to 8 of the notes that app may see, Private ones too if you've allowed it, go to a model at Cloudflare. If Cloudflare is busy, slow, down or low for the day, they go to Ollama Cloud, an outside service, so sometimes both get them. We don't keep the question, the notes or the answer.
- **Your email address goes to Resend,** the mail provider, whenever AI With Me sends you a sign-in code or a notice.
- **WhatsApp replies and daily counts go to Meta,** if you use WhatsApp.
- **Your email address goes to Stripe** at checkout, if you choose a paid plan.
- **A memory link shows notes to whoever has it.** Anyone with the link sees the notes in its topics, Private and Public alike. Revoke it if it might have leaked.

## What stays behind

- **If you delete your account,** your notes stay in your storage. Deleting removes your account from AI With Me, disconnects every AI app, and removes your memory links and computers. This can't be undone. The AI With Me app stays installed on GitHub until you remove it there.
- **If you forget a note on GitHub,** its file is deleted in a new commit. Git history keeps the old file until you rewrite that history or delete the repo.
- **If you forget a note on Google Drive,** the file goes to Drive's trash, so you can restore it there.
- **The Siri key** is a text file the Shortcut saves in iCloud Drive, at `Shortcuts/AI With Me key.txt`. With it, Siri saves Public notes and recalls only your Public notes. Anyone who can open that file can use the key. To stop it working, disconnect it on Home, under Your AI apps, in Siri and Shortcuts.

## The words

- **Memory:** the notes your AI apps save for you and read back later, in any app you connect.
- **Note:** one thing saved. It has your words, a level (Private or Public) and topics.
- **Storage:** where your notes are kept. That's your own private GitHub repo, or your WordPress site (through the plugin), or your own computer.
- **Computer:** your own Mac or Linux computer, running AI With Me's small program and acting as your storage. See [Notes on your computer](notes-on-your-computer.md).
- **Private:** notes that reach only the AI apps you've let see Private notes.
- **Public:** notes that every AI app you've given Public can see. They're never on the internet. [Note levels](note-levels.md) says more about both.
- **Topics:** short labels on a note, like "garden" or "work", so an app can find related notes. "All topics" means every note.
- **AI app:** Claude, ChatGPT, or any app you connect. Each one asks you first on an Allow screen. You can disconnect it at any time on Home, under Your AI apps.
- **Memory link:** a web address that lets an AI which can only open web pages read your notes in the topics you choose. Give it only to an AI you use.
- **Conversations:** when you turn this on for an app, that app can ask your other AI apps a question, and can answer questions they ask. It's off until you turn it on, and then it's on for each app you choose, as Your AI apps on Home shows.
- **Decisions:** your own record of the calls you've made. Your AI apps don't read these yet. Only you can add or change them.
