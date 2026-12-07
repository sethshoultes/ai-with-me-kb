---
title: Connecting your AI to your WordPress site, by chat
summary: Your AI reads what your site publishes for AI apps, sets up your memory first, connects itself, and walks you through Agent sign-in if you run an AI agent. You read nothing first.
page_level: public
topics: [setup, wordpress, connecting, agent-sign-in, memory]
sources:
  - sethshoultes/ai-with-me-skills#6
  - sethshoultes/ai-with-me-skills#8
  - sethshoultes/ai-with-me-skills:setup/ai-with-me-setup-agent-connection/SKILL.md@00675f712
  - sethshoultes/ai-with-me-agent-login:src/Admin.php
  - sethshoultes/ai-with-me:src/Admin/Menu.php
  - sethshoultes/ai-with-me-cloud:src/pages.ts@5f67303eb
reviewed: 2026-12-07
status: current
---

# Connecting your AI to your WordPress site, by chat

You don't have to read a setup page. Tell your AI the address of your site and ask it to connect. It does the reading, tells you in plain words what it found, and says what you'll see before each click.

Your AI never asks for a password, a code or a token in the chat. You type those only on your own site's pages or on AI With Me's.

## What your AI reads on your site

Your site publishes a few small files for AI apps. Your AI reads them itself:

- **`/.well-known/ai-catalog.json`**, the list of what your site offers AI apps. It names your site, the AI With Me version, and the address apps connect to, which ends in `/wp-json/ai-with-me/v1/mcp`.
- **The connection address.** Asked without signing in, it refuses and names a second address that describes the sign-in.
- **That sign-in description.** It says your own site signs apps in, with your own WordPress login. There's nothing new to remember.
- **Your login page.** If it shows "AI agent? Email me a sign-in link", Agent sign-in is on.

If the first file is missing, AI With Me isn't installed or switched on yet. See [Installing and updating](installing-and-updating.md). If the connection address doesn't name a sign-in description, your host is blocking the hidden files apps use. In WordPress, Tools, then Site Health, names the fix.

## Your memory comes first

Your notes live in your AI With Me account, not in your site, so they follow you to every site and app. Your AI sets that up before anything else:

1. It adds `https://mcp.ai-with-me.com` to your app. You sign in with your email and a 6-digit code.
2. The first time, it asks you to connect a private GitHub repository for your notes: a new one with nothing in it, where you install the AI With Me app on GitHub for that one repository. Keeping notes on your own computer is coming, but its setup command isn't published yet. See [Notes on your computer](notes-on-your-computer.md).
3. On the Allow screen, tick the same boxes for every app you connect, so every app finds every note. See [Note levels](note-levels.md).

## Then your site

Your AI adds your site's connection address to your app. You sign in to your own site and see the Allow screen. Pick the smallest choice that does the job; Write drafts is a good start. See [How connecting works](how-connecting-works.md).

## An AI agent of your own

Skip this if you only use a chat app. It's for an AI that works on its own, opens your site in its own browser, and has its own email inbox. In WordPress, open the AI With Me menu, then More, then Agent sign-in. Approve the agent's own email address and pick a role. The agent then asks for a one-time link on your login page each time it signs in. See [Agent sign-in](agent-sign-in.md).

## Check it worked

Your AI saves a note about what it set up. Open a new chat, or another app you connected the same way, and ask "What did I connect my site to?". The answer comes from that note.
