---
title: Build a site on Cloudflare Pages, with a memory that follows you
summary: How your AI app can help you put a first website on Cloudflare Pages by dragging in a folder, and keep one AI With Me memory that comes with you to every site and app.
page_level: public
topics: [setup, cloudflare-pages, static-site, memory]
sources:
  - sethshoultes/ai-with-me-skills#2
  - sethshoultes/ai-with-me-skills:setup/ai-with-me-setup-cloudflare-pages/SKILL.md@5abbc9149
  - sethshoultes/ai-with-me-cloud:src/pages.ts
  - https://developers.cloudflare.com/pages/get-started/direct-upload/
reviewed: 2026-12-06
status: current
---

# Build a site on Cloudflare Pages, with a memory that follows you

Never built a website? With Cloudflare Pages you don't need Git or a command line. Your AI app writes the page with you, and you drag a folder into your browser.

## Your memory follows you, not the site

Your memory lives in your AI With Me account. So it isn't tied to this site. When you build your next one, on GitHub Pages or on WordPress, it comes along, and so does every AI app you connect.

## What you'll do

**The site, about 10 minutes:**

1. Make a free Cloudflare account, if you don't have one.
2. Your AI app writes a home page with you. You save it as `index.html` in a new folder on your computer.
3. In Cloudflare, go to Workers & Pages, then Create application, then Get started, then Drag and drop your files.
4. Name the project, drag your folder in, and press Deploy site. Your site is at `<name>.pages.dev`.

**Your memory, about 5 minutes:**

1. Connect your AI app to `https://mcp.ai-with-me.com`, and sign in with your email and the code it sends you.
2. The first time, it asks where your notes live. Make a free GitHub account if you need one, then a private repository for notes only, with no README, and install the AI With Me app on GitHub for that one repository.
3. On the Allow screen, leave Public ticked. Tick the same boxes for every app you connect, so they all find the same notes.

**The proof:** your AI app saves a note with your site's address. You open a new chat, or another connected app, and ask where your website is. It knows.

## Changing your site later

Change `index.html` in your folder. Then in your Cloudflare project, press Create a new deployment and drag the folder in again. A drag-and-drop project can hold up to 1,000 files, each up to 25 MiB.

## Getting the skill

The steps are a skill your AI app can follow, in [ai-with-me-skills](https://github.com/sethshoultes/ai-with-me-skills), under `setup/ai-with-me-setup-cloudflare-pages`.

## Good to know

- **Your notes are files** in your private GitHub repository, not on Cloudflare. You can read, change or delete them on GitHub.
- **WordPress's own Memory** keeps its notes on that site, separately. Moving notes between the two isn't built yet. For now, the memory that follows you is the one in your AI With Me account.
