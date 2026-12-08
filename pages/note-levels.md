---
title: Note levels
summary: Every note you save is Private or Public, and the level decides which of your AI apps can read it.
page_level: public
topics: [memory, notes, levels, privacy]
sources:
  - sethshoultes/ai-with-me-dev:docs/note-format.md@3786f71
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-05-memory-levels-and-teams-design.md@3786f71
  - sethshoultes/ai-with-me-dev#113
  - sethshoultes/ai-with-me:src/OAuth/Consent.php@8bd87cc
  - sethshoultes/ai-with-me:readme.txt@8bd87cc
  - sethshoultes/ai-with-me-memory-dev:readme.txt@870615f
  - https://ai-with-me.com/docs/ (read 2026-12-06)
  - sethshoultes/ai-with-me-dev:src/Admin/Menu.php@785d7d83
  - sethshoultes/ai-with-me-cloud:src/pages.ts@e5071afd
  - sethshoultes/ai-with-me-cloud:src/memory.ts@e5071afd
reviewed: 2026-12-08
status: current
---

# Note levels

You might trust one AI app with your personal notes and want another to see only the everyday ones. Levels let you choose.

## The two levels

Every note your app saves with the Memory add-on is one of two levels:

| Level | What it's for | Which of your apps can read it |
|---|---|---|
| **Public** | Things any of your AIs may know | Every app you gave Public |
| **Private** | Personal notes | Only the apps you gave Private |

"Public" means any of *your* AI apps. It never means the internet. A Public note isn't published anywhere.

A note with no level counts as Private. So older notes, saved before levels existed, never open up by accident.

## Choosing what each app sees

When you connect an app, the Allow screen asks what it can see. Public starts ticked and Private starts unticked, so a new app sees only Public notes until you say otherwise. You can change this later for each app under Your AI apps in the AI With Me menu. Each app needs at least one level, or you disconnect it.

An app reads and writes only the levels you gave it. To an app without Private, a Private note simply isn't there: it can't find it, read it or forget it.

When your app saves a note, it uses the level it asks for, if it holds that level. If it doesn't ask, the note is Private when the app holds Private, and Public otherwise. An app can never save a note at a level it couldn't read back.

Your apps have no edit tool. To move a note to a different level, your app saves it again at the new level and forgets the old one.

You can change a note's words yourself. In WordPress, open AI With Me, then Memory, and press Edit or Forget on one of your notes. On your account at mcp.ai-with-me.com, the Memory tab has Edit. An edited note keeps its level and names you, not the app that wrote the old text.

## Levels and other people

Levels are about your apps. Other people are a separate question:

- **Your notes are yours.** Nobody else on your site sees them through their apps unless you share one. A shared note can be read by anyone on your site who can connect an AI app, but only you can forget it.
- **Your team's notes** live in team memory, a third choice on the Allow screen called Team. It works differently: see [Team memory](team-memory.md).
- A site administrator can still read the site's database. Levels control what AI apps see, not what an administrator can reach.

## If your notes are kept as files

If your notes live in a GitHub repository or on your computer, each note is a plain text file, and its level is a line near the top, such as `level: "private"`.
