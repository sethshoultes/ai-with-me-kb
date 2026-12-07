---
title: Build a site on Vercel, with a memory that follows you
summary: Put a first website on Vercel with one Deploy button, and keep one AI With Me memory that comes with you to every site and app.
page_level: public
topics: [setup, vercel, static-site, memory]
sources:
  - sethshoultes/ai-with-me-dev#166
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-07-vercel-beyond-the-file.md
  - sethshoultes/ai-with-me-vercel-starter@0d5014e3
  - https://ai-with-me-vercel-starter.vercel.app (read 2026-12-07)
  - https://vercel.com/docs/deploy-button
  - https://mcp.ai-with-me.com/.well-known/ai-catalog.json
reviewed: 2026-12-07
status: current
---

# Build a site on Vercel, with a memory that follows you

Never built a website? One button puts a small site on Vercel, ready for you to change. By the end you have a page on the internet, and a memory your AI apps share.

## Your memory follows you, not the site

Your memory lives in your AI With Me account. So it isn't tied to this site. When you build your next one, on GitHub Pages, Cloudflare Pages or WordPress, it comes along, and so does every AI app you connect.

## What you'll do

**The site, about 10 minutes:**

1. Open [the AI With Me starter for Vercel](https://github.com/sethshoultes/ai-with-me-vercel-starter) and press **Deploy**.
2. Sign in to Vercel. If you don't have an account, you can make a free one with your GitHub account.
3. Vercel copies the starter into a new repository in your own GitHub, then builds and deploys it. Name it, or keep "my-site".
4. When it's done, Vercel shows your site's address, ending in `.vercel.app`. Open it.

**Your memory, about 5 minutes:**

1. Open [your AI With Me account](https://mcp.ai-with-me.com/account) and sign in with your email and the code it sends you. The first time, it asks where your notes live, like your own private GitHub repository.
2. In your AI app, add a connection with the address `https://mcp.ai-with-me.com`, the same way as on [Connecting each app](connecting-each-app.md). Sign in with your email and press Allow.
3. On the Allow screen, leave Public ticked. Tick the same boxes for every app you connect, so they all find the same notes.

**The proof:** your AI app saves a note with your site's address. You open a new chat, or another connected app, and ask where your website is. It knows.

## What the starter has

- **A Next.js site.** Change the home page in `app/page.js`, in your new repository. Each change you save there deploys again.
- **One file that tells AI apps where your memory lives,** `public/.well-known/ai-catalog.json`. It's the same file as on [AI With Me on a Vercel site](vercel-site.md). It names no person and no account. It doesn't connect your site to anyone, and it doesn't prove who owns anything.

Already have a site on Vercel? You don't need the starter. Add the one file instead: see [AI With Me on a Vercel site](vercel-site.md).

## Good to know

- **Vercel shows requests** for your pages and for the one file. Your AI apps talk to AI With Me directly, so your notes never pass through your site. Your connected apps are on your AI With Me account page.
- **Your notes stay in the store you chose,** not on Vercel.
- **WordPress's own Memory** keeps its notes on that site, separately. For now, the memory that follows you is the one in your AI With Me account.
