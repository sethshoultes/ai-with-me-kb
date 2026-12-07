---
title: Where your notes live, and what AI With Me keeps
summary: Where your notes are kept, what AI With Me holds about you, what stays behind when you forget or delete, and what each word on your account means.
page_level: public
topics: [account, words, trust, privacy, memory]
sources:
  - sethshoultes/ai-with-me-dev#238
  - sethshoultes/ai-with-me-cloud:AGENTS.md@e3d2f250
  - sethshoultes/ai-with-me-cloud:src/pages.ts@e3d2f250
  - sethshoultes/ai-with-me-cloud:src/lib/crypto.ts@e3d2f250
  - sethshoultes/ai-with-me-cloud:src/oauth/levels.ts@e3d2f250
reviewed: 2026-12-07
status: under review
---

# Where your notes live, and what AI With Me keeps

Your notes live in your storage. That's your own private GitHub repo, your WordPress site, your Google Drive or your own computer. You choose it, and you can change it. AI With Me carries each note between your AI app and your storage, and doesn't keep a copy.

That's nearly the whole story. The rest is below, plainly, so you can decide for yourself.

## What AI With Me keeps

- **No copy of your notes.** A note passes through AI With Me for the one call that carries it, then it's gone.
  - The one exception: if your computer is off when a note is saved, the note waits for up to 30 days, sealed so that only that computer can open it.
- **No GitHub token.** For each call, AI With Me asks GitHub for a key that works for one hour on your one repo. It uses the key, then forgets it.
- **One key for Google Drive,** if you link it. It's kept sealed, and it lets AI With Me ask Google for access when an app needs your notes. Unlinking Drive removes it.
- **Your email address,** sealed, so you can sign in.
- **Logs with ids and counts only.** No log line holds a note's words, your email address or a key.

## What leaves AI With Me

- **Decisions go to Ollama Cloud.** When an app you allow asks what you would decide, its question and your decisions go to a model provider, Ollama Cloud, for the answer.

## What stays behind

- **If you delete your account:**
  - Your notes stay in your storage.
  - Deleting removes your account from AI With Me, disconnects every AI app, and removes your memory links and computers. This can't be undone.
  - The AI With Me app stays installed on GitHub until you remove it there.
- **If you forget a note:**
  - On GitHub, its file is deleted in a new commit. Git history keeps the old file until you rewrite that history or delete the repo.
  - On Google Drive, the file goes to Drive's trash, so you can restore it there.
- **The Siri key:**
  - The Shortcut saves it as a text file in iCloud Drive, at `Shortcuts/AI With Me key.txt`.
  - With that key, Siri saves Public notes and recalls only your Public notes.
  - Anyone who can open that file can use the key. Disconnect it on the AI apps tab to stop it working.

## The words

- **Memory:** the notes your AI apps save for you and read back later, in any app you connect.
- **Note:** one thing saved. It has your words, a level (Private or Public) and topics.
- **Storage:** where your notes are kept. That's your own private GitHub repo, your WordPress site, your Google Drive or your own computer.
- **Computer:** your own Mac or Linux computer, running AI With Me's small program and acting as your storage. See [Notes on your computer](notes-on-your-computer.md).
- **Private and Public:** every note has one of these two levels.
  - Private notes reach only the AI apps you've let see them.
  - Any of your own AI apps can see Public notes, but they're never on the internet.
  - [Note levels](note-levels.md) says more.
- **Topics:** short labels on a note, like "garden" or "work", so an app can find related notes. "All topics" means every note.
- **AI app:** Claude, ChatGPT, or any app you connect. Each one asks you first on an Allow screen. You can disconnect it at any time on the AI apps tab.
- **Memory link:** a web address that lets an AI which can only open web pages read your notes in the topics you choose.
  - Anyone with the link sees those notes, Private and Public alike.
  - Give it only to an AI you use, and revoke it if it might have leaked.
- **Conversations:** when you turn this on for an app, that app can ask your other AI apps a question, and can answer questions they ask. It's off until you turn it on.
- **Decisions:** choices you've made that your AI apps follow. Only you can add or change them. An app you allow can ask what you would decide (see "What leaves AI With Me" above).
