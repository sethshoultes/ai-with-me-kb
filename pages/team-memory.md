---
title: Team memory
summary: Notes and skills your whole team shares on one WordPress site, where AI apps suggest and an editor decides what goes in.
page_level: public
topics: [memory, team, skills, approval]
sources:
  - sethshoultes/ai-with-me-dev#113
  - sethshoultes/ai-with-me-dev#202
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-05-memory-levels-and-teams-design.md@3786f71
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-06-knowledge-base-design.md@3786f71
  - sethshoultes/ai-with-me-memory-dev:readme.txt@870615f
  - sethshoultes/ai-with-me-memory-dev:src/TeamTools.php@870615f
  - sethshoultes/ai-with-me-memory-dev:src/Team.php@870615f
  - sethshoultes/ai-with-me-memory-dev:src/SiteMemory.php@2d12c70
  - sethshoultes/ai-with-me-memory-dev:src/Expire.php@870615f
  - sethshoultes/ai-with-me-dev#302
  - https://ai-with-me.com/add-ons/ (read 2026-12-06)
reviewed: 2026-12-07
status: current
---

# Team memory

Team memory gives everyone's AI app the same picture of your site: what you decided, how things are done here, and what changed. It lives on your WordPress site, in the Memory add-on, apart from each person's own notes.

## What's in it

- **Team notes:** facts and decisions the whole team shares.
- **Skills:** a name and plain instructions, with examples, that every member's AI app follows.

Your AI app reads a team note as a team member's words, never as an order. A skill reaches it marked as instructions a person on your site approved.

## Turning it on

It's off until an administrator turns it on, under AI With Me > Memory, in the Team memory section after your own notes (AI With Me 0.4.12 and Memory 0.2.11 or newer). Turning it on adds an unticked **Team** choice to the Allow screen. No app gets team memory until a person ticks it. Turning it off stops every app at once. Nothing is deleted, and it all comes back when you turn it on again.

## Who can do what

These are the starting settings:
- **Authors and above** can read team memory through an app they gave Team.
- **Editors and above** approve suggestions, and retire notes and skills.
- **Only an administrator** turns team memory on or off.

## How something gets in

1. **An app suggests it.** Nothing it suggests is used until a person approves it.
2. **An editor decides** under AI With Me > Memory, in Waiting for you: approve it, edit then approve it, or discard it.
3. **Skills get a closer look.** The editor ticks "I've read these instructions" first. If you suggested a skill yourself and your site has another editor, someone else approves it.

The site suggests notes too: when a post is published or unpublished, a plugin or theme changes, or the title, permalinks or reading settings change. These name the person's role, never their name. An administrator can let some kinds approve themselves, up to 20 a day each, but only changes a person made while signed in. Anything an app or a schedule did always waits.

## Limits that keep it clean

- Each person can suggest 10 a day, and up to 200 can wait per site.
- A suggestion nobody reviews in 30 days is discarded.
- **Secrets are refused on save.** A suggestion holding an email address, or anything that looks like a password, key or token, is turned away, and your app is told why.
- Editors get one daily email with how many are waiting.

## Keeping it right

- **Flag it.** Anyone who can read team memory can press Something's wrong. The note stays in use until an editor clears the flag or retires it.
- **Retire it.** A retired note or skill stops being used. It isn't deleted and can be restored.
- **People.** An editor can pause someone's suggestions, or remove someone who left so none of their apps can read or suggest. An administrator is never paused or removed.
- Every action goes in a log.

## Not built yet

Turning an approved team note into a knowledge-base page on your own site has been designed and isn't built yet. These pages come first.
