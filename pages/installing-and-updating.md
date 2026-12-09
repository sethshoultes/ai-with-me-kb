---
title: Installing and updating
summary: What your WordPress site needs, how to install AI With Me, and how updates reach you.
page_level: public
topics: [install, updates, wordpress, cloudpanel, troubleshooting]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/
  - sethshoultes/ai-with-me-dev:src/Admin/Health.php@9e81e7d
reviewed: 2026-12-08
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

Then follow [How connecting works](how-connecting-works.md), and the steps for your app on [Connecting each app](connecting-each-app.md). Prefer a terminal? One command adds AI With Me to Claude Code, Codex, Cursor or VS Code: see [Notes on your computer](notes-on-your-computer.md#add-ai-with-me-to-an-app).

## If AI apps can't find how to sign in

Your AI app first looks for your site's sign-in details at addresses that start with `/.well-known/`. If those don't reach WordPress, no app can connect, and the AI With Me menu says "AI apps cannot find how to sign in".

- **Plain permalinks:** choose any permalink structure other than Plain, in Settings, Permalinks.
- **If your host is CloudPanel:** its standard setup stops AI apps before they reach WordPress. In CloudPanel, click Sites, open your site, then click the tab labelled Vhost. Find the line that starts with:

  `location ~ /.well-known {`

  Change only that start to:

  `location ^~ /.well-known/acme-challenge/ {`

  Leave the rest of the block as it is. CloudPanel applies it when you save. Your site's security certificate keeps renewing on its own; this change leaves that part alone.
- **Another host:** ask your host to let requests to `/.well-known/` reach WordPress.

Once the addresses reach WordPress, AI apps can also find your site from its address alone. AI With Me checks again every 10 minutes, so the message can stay for a few minutes after you save. Reload the page to check.

## Keep it up to date

About twice a day, AI With Me asks ai-with-me.com whether there's a newer version. When there is, it shows up on your WordPress updates screen like any other plugin, and you update it there.

The check is signed, so your site knows each new version came from us. The Memory and post-type store add-ons update the same way. You can [see what's new](https://ai-with-me.com/changelog/) on our changelog.
