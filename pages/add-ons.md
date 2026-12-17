---
title: Add-ons
summary: Each add-on is its own free plugin installed next to AI With Me, and this page says how Memory and the post-type store fit in.
page_level: public
topics: [add-ons, memory, plugins, wordpress]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/
  - sethshoultes/ai-with-me-dev:src/Admin/Menu.php@785d7d83
reviewed: 2026-12-08
status: current
---

# Add-ons

Each add-on is its own plugin, installed next to AI With Me, so you add only what you want. AI With Me and its add-ons are free and open source. You'll find them all on [our add-ons page](https://ai-with-me.com/add-ons/).

## Memory

Memory lets your AI app keep notes on your site.

After you activate it, an administrator switches it on in the AI With Me menu, on the Settings tab. Then connect your AI app again, so it gets the new tools.

Which notes each app can see is on [Note levels](note-levels.md). Notes your whole team shares are on [Team memory](team-memory.md).

## Where Memory keeps your notes

- **The post-type store** keeps your notes as private posts on your site, instead of in AI With Me's own storage.
- **The GitHub store** keeps them as files in your own private GitHub repo. See [Keeping your notes in your own GitHub repo](notes-on-github.md).

## Other pages on add-ons and features

- [Agent sign-in](agent-sign-in.md): an add-on that lets an AI agent you approve sign in with a one-time email link.
- [Case studies](case-studies.md): an add-on that lets your AI app turn a job and its video into a draft blog post, and shows your published jobs as cards and related jobs.
- [Tasks on your WordPress site](tasks-on-wordpress.md): an add-on that keeps your to-do list on your site, so every AI app you allow shares one list.
- [The settings switch](settings-switch.md): letting an AI app you trust switch AI With Me's features off for you.

## Removing AI With Me

If you ever deactivate or remove AI With Me, delete Memory first. If you don't, its notes may stay behind on your site.

Memory and the post-type store update the same way AI With Me does. See [Installing and updating](installing-and-updating.md).
