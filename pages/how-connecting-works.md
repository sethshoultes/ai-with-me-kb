---
title: How connecting works
summary: How you connect your AI app to your WordPress site, what the Allow screen asks you, and what to do when an app can't find how to sign in.
page_level: public
topics: [connect, allow-screen, apps, troubleshooting]
sources:
  - https://ai-with-me.com/connect/ (read 2026-12-06)
  - https://ai-with-me.com/connect/one-try/ (read 2026-12-06)
  - https://ai-with-me.com/docs/ (read 2026-12-06)
  - https://ai-with-me.com/docs/find/ (read 2026-12-06)
  - sethshoultes/ai-with-me:src/OAuth/Consent.php@8bd87cc
  - sethshoultes/ai-with-me:readme.txt@8bd87cc
  - sethshoultes/ai-with-me-dev#113
  - sethshoultes/ai-with-me-dev#191
  - sethshoultes/ai-with-me-dev#196
reviewed: 2026-12-06
status: current
---

# How connecting works

You connect each AI app once. After that, it can leave drafts and, with Memory, keep notes for you.

## What you need

- WordPress 6.9 or newer, on PHP 8.1 or newer, as a single site (not a multisite network).
- AI With Me, plus the free MCP Adapter plugin from WordPress.org, which lets AI apps talk to WordPress.
- A public address that starts with https. Your AI app reaches your site over the internet, so a site that lives only on your computer won't work.

## The three steps

1. **Copy your address.** In WordPress, open the AI With Me menu, then Connect an AI app. Pick your app and press Copy address. Lost it? Type your site's address at mcp.ai-with-me.com/find (AI With Me 0.4.2 or newer).
2. **Paste it into your app** as a custom connector. A connector is how an AI app links to another service.
3. **Sign in and press Allow.** The app sends you to your own site. Sign in with your normal WordPress login, and you'll see the Allow screen.

Our [Connect your AI app](https://ai-with-me.com/connect/) page has the steps for ChatGPT, Claude, Claude Code, Codex, Gemini, Grok and Muse. Any app that lets you add your own connector can connect. Two things to know: on ChatGPT's Pro plan the app can read your site but can't leave drafts, and Muse connects from your computer, not your phone.

## What you see on the Allow screen

- **Who's connecting.** "Claude wants to work on yoursite.com", then "Signed in as" and your name. If that's not you, press **Not you?**. The app will act as that person.
- **What it may do.** Write drafts (you publish them), Publish its own posts (like an Author), Edit anything (like an Editor), or Everything I can do (like an Administrator). Anything above your own role is greyed out. An app can never do more than you can.
- **Which notes it can see**, when Memory is on: Public (ticked to start), Private (unticked), and Team if your site has team memory. See [Note levels](note-levels.md).
- **What it can use.** Each tool it gets, with a warning for any that can change or remove things.
- **The app's name and where it sends you back.** Only press Allow if you just started connecting an app yourself.

Publishing is a separate switch. An administrator turns it on under Features, then the person the app acts as presses Let it publish next to that app under Your AI apps. You can change any choice later there, or press Disconnect.

## When the app waits forever

Some hosts block the hidden address AI apps use to find your site's sign-in, CloudPanel's standard setup among them. Today, Tools > Site Health tells you ("AI apps cannot find how to sign in") and what to change. On CloudPanel, that's one line in your site's web server settings: replace `location ~ /.well-known` with `location ^~ /.well-known/acme-challenge/`.

A plainer warning is built and waiting for the next release: the Connect tab will say "Connecting an app will wait until this is fixed", with the fix under How to fix it.
