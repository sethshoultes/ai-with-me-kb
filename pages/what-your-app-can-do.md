---
title: What your AI app can and can't do
summary: What your AI app can do on your WordPress site, what stays out of its reach, and how publishing and its undo work.
page_level: public
topics: [tools, drafts, publishing, images, safety]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/
  - sethshoultes/ai-with-me-dev:src/Admin/Menu.php@785d7d83
  - sethshoultes/ai-with-me-dev:src/Abilities/Writes.php@785d7d83
  - sethshoultes/ai-with-me-dev:readme.txt@785d7d83
reviewed: 2026-12-08
status: current
---

# What your AI app can and can't do

Before you let an AI app work on your site, you want to know where it stops. Here's the short answer: it writes drafts, AI With Me's own tools can't delete a post, and your pages, comments, users, plugins and settings are out of its reach.

## The tools

Everything your app can do comes from a list of tools. A tool is one job the app can ask your site to do. The list comes straight from the plugin, so it always matches the version you download, and your app reads it when it connects. It's written for your app, so you don't need to read it to use AI With Me. The tools AI With Me's own service gives your app, wherever your site runs, are on [ai-with-me.com/tools](https://ai-with-me.com/tools/), with the plugin's own.

- **Drafts by default.** AI With Me's own tools write drafts.
- **Publishing is opt-in.** The publishing tools work only for an app you switched publishing on for, and only on the signed-in person's own posts.
- **No deleting.** None of AI With Me's own tools can delete a post.
- **Out of reach:** pages, comments, users, plugins and settings.
- **Memory's tools** appear only after an administrator switches Memory on.

## Tools from other plugins

Another plugin can add more tools, but only if you let it. A plugin that adds tools starts switched off, and an administrator turns it on in the AI With Me menu, on the Settings tab. The sign-in page names the plugin behind each extra tool and says what it can do, including when a tool can delete.

## Will it publish without me?

Not unless it's switched on. Everything it writes is a draft that only you and your team can see until it's published.

If an administrator turns publishing on in the AI With Me menu, on the Settings tab, and the person the app acts as presses Let it publish next to it under Your AI apps, that app can publish, schedule and unpublish your own posts. Each one is listed there with an undo. The undo can't recall emails, feeds or pingbacks already sent.

An administrator can switch publishing off for the whole site. When publishing is off for an app, it still sees the publishing tools, and it's told in plain words why it can't use them.

## Can I undo what it changed?

Yes. Every draft it makes, every edit, every image it adds and every change to categories and tags is listed in the AI With Me menu under More, in What AI apps changed. Undo works while nobody has changed it since:

- A draft goes to the trash.
- An edit goes back to the version before it.
- An image is deleted, after you confirm, while no post uses it. One in use says "In use".
- Categories and tags come back as they were.

One that has changed since says "Changed since" instead of offering an Undo that can only fail.

## Can it change a post that's already live?

No. It can only change drafts and pending posts. Ask it to change a live post, and it tells you to edit that one in WordPress.

## Is a picture it adds private until I publish?

No. It goes into your Media Library and has a public address straight away. Anyone who knows that address can open it. To take one back, undo it under More, or delete it from the Media Library.
