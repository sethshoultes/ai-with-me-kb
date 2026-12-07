---
title: Moving between a static site and WordPress, with your memory
summary: How your AI With Me memory comes with you when you go from a simple static site to WordPress, or the other way round.
page_level: public
topics: [setup, wordpress, static-site, memory]
sources:
  - sethshoultes/ai-with-me-skills#2
  - sethshoultes/ai-with-me-skills:setup/ai-with-me-setup-static-and-wordpress/SKILL.md@f2785d88b
  - sethshoultes/ai-with-me-dev:docs/architecture/2026-12-05-ai-with-me-family.md
  - sethshoultes/ai-with-me-dev:docs/note-format.md
reviewed: 2026-12-06
status: current
---

# Moving between a static site and WordPress, with your memory

Maybe you started with a simple page on GitHub Pages or Cloudflare Pages, and now you want WordPress for a blog or a shop. Or you're on WordPress and want a quick page on the side. Either way, your AI With Me memory comes with you.

## Why it follows you

Your memory lives in your AI With Me account, not in any one site. You connect your AI app to your account once. Then each site is just where you build. Your app reads the same notes whichever site you're working on.

## Two connections, two jobs

- **Your account,** at `https://mcp.ai-with-me.com`, is your memory.
- **Your WordPress site** is for posts and drafts on that site. You connect your app to it too, from the AI With Me menu in WordPress, under Connect an AI app. See [How connecting works](how-connecting-works.md).

## From a static site to WordPress

1. Install the free MCP Adapter plugin and AI With Me on your WordPress site. See [Installing and updating](installing-and-updating.md).
2. Leave the Memory add-on off for now. Your memory already lives in your account, and the add-on would start a separate set of notes on the site.
3. Connect your AI app to the site. Now it can recall what it knows about your first site, and write WordPress drafts about it.

## From WordPress to a static site

1. If you've been using the Memory add-on, your notes so far live on your WordPress site. **Moving them to your account isn't built yet.** They stay there and keep working there.
2. Set up your account memory, and keep new notes that should follow you there.
3. Build the static site. See [Build a site on GitHub Pages](site-on-github-pages.md) or [Build a site on Cloudflare Pages](site-on-cloudflare-pages.md).

## Good to know

- **Your WordPress site's Memory and your account can't share notes yet.** Each one refuses a notes repository the other is already using. When moving notes is built, this page will say how.
- **Tick the same boxes on the Allow screen for every app,** so every app finds the same notes.

## Getting the skill

The steps are a skill your AI app can follow, in [ai-with-me-skills](https://github.com/sethshoultes/ai-with-me-skills), under `setup/ai-with-me-setup-static-and-wordpress`.
