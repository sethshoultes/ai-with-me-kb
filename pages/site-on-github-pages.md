---
title: Build a site on GitHub Pages, with a memory that follows you
summary: How your AI app can help you put a first website on GitHub Pages, and keep one AI With Me memory that comes with you to every site and app.
page_level: public
topics: [setup, github-pages, static-site, memory]
sources:
  - sethshoultes/ai-with-me-skills#2
  - sethshoultes/ai-with-me-skills:setup/ai-with-me-setup-github-pages/SKILL.md@a059f8ee6
  - sethshoultes/ai-with-me-cloud:src/pages.ts
  - https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
  - https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
reviewed: 2026-12-06
status: current
---

# Build a site on GitHub Pages, with a memory that follows you

Never built a website? Your AI app can walk you through it, one click at a time. By the end you have a page on the internet, and a memory your AI apps share.

## Your memory follows you, not the site

Your memory lives in your AI With Me account. So it isn't tied to this site. When you build your next one, on Cloudflare Pages or on WordPress, it comes along, and so does every AI app you connect.

## What you'll do

**The site, about 15 minutes:**

1. Make a free GitHub account, if you don't have one.
2. Make a new public repository. That's a folder GitHub keeps for you.
3. Add the home page your AI app writes with you, plus a file called `.nojekyll` with any one letter in it (GitHub won't save an empty file).
4. Turn on GitHub Pages: Settings, then Pages, then "Deploy from a branch", `main` and `/ (root)`, then Save.
5. Wait up to 10 minutes, and open `https://<your GitHub name>.github.io/<repository name>/`.

**Your memory, about 5 minutes:**

1. Connect your AI app to `https://mcp.ai-with-me.com`, and sign in with your email and the code it sends you.
2. The first time, it asks where your notes live. Make a second, private repository for notes only, with no README, and install the AI With Me app on GitHub for that one repository.
3. On the Allow screen, leave Public ticked. Tick the same boxes for every app you connect, so they all find the same notes.

**The proof:** your AI app saves a note with your site's address. You open a new chat, or another connected app, and ask where your website is. It knows.

## Getting the skill

The steps are a skill your AI app can follow, in [ai-with-me-skills](https://github.com/sethshoultes/ai-with-me-skills), under `setup/ai-with-me-setup-github-pages`.

## Good to know

- **Free GitHub accounts** can publish only public repositories on GitHub Pages. Your notes repository stays private, and it isn't published.
- **Your notes are files** in your private repository. You can read, change or delete them on GitHub.
- **If your GitHub account already has its own web address for Pages,** your site appears there instead of github.io.
- **WordPress's own Memory** keeps its notes on that site, separately. Moving notes between the two isn't built yet. For now, the memory that follows you is the one in your AI With Me account.
