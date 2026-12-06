---
title: Installing and updating
summary: What your WordPress site needs, how to install AI With Me, and how updates reach you.
page_level: public
topics: [install, updates, wordpress]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/
reviewed: 2026-12-06
status: current
---

# Installing and updating

Install AI With Me once, and your AI app can start leaving drafts on your site. Every post it writes starts as a draft, and pressing Disconnect cuts an app off at once.

## What you need

- WordPress 6.9 or newer, and PHP 8.1 or newer.
- One free helper plugin from WordPress.org called MCP Adapter, which is how AI apps talk to your site.
- A site on the internet at an https address, because your AI app reaches it from outside.
- A single WordPress site. AI With Me isn't for a multisite network.

## Install it

1. Install and activate the [MCP Adapter](https://wordpress.org/plugins/mcp-adapter/) plugin.
2. [Download AI With Me](https://ai-with-me.com/download/), upload the zip on your WordPress Plugins screen, and activate it. WordPress won't activate it until the adapter is active.
3. Open the AI With Me menu. Under Connect an AI app, pick your app and press Copy address. That's the address you give your AI app.

Then follow [How connecting works](how-connecting-works.md), and the steps for your app on [Connecting each app](connecting-each-app.md).

## Keep it up to date

About twice a day, AI With Me asks ai-with-me.com whether there's a newer version. When there is, it shows up on your WordPress updates screen like any other plugin, and you update it there.

The check is signed, so your site knows each new version came from us. The Memory and post-type store add-ons update the same way. You can [see what's new](https://ai-with-me.com/changelog/) on our changelog.
