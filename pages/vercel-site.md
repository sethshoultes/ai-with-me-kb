---
title: AI With Me on a Vercel site
summary: With one small file, your site on Vercel can say where your AI With Me memory lives, while your notes stay in storage you choose.
page_level: public
topics: [vercel, connect, account, memory]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/connect/vercel/
  - sethshoultes/ai-with-me-cloud:src/router.ts@e5071afd
reviewed: 2026-12-08
status: current
---

# AI With Me on a Vercel site

No WordPress? Your site on Vercel can still say where your memory lives, with one small file. It works with your AI With Me account at mcp.ai-with-me.com, and your notes stay in storage you choose.

## Set it up once

1. **Open your account.** In your browser, open [your AI With Me account](https://mcp.ai-with-me.com/account) and sign in with your email. Connect your own private GitHub repo for your notes. You can keep them on your own computer instead: see [Notes on your computer](notes-on-your-computer.md).
2. **Add the file.** Download [ai-catalog.json](https://mcp.ai-with-me.com/.well-known/ai-catalog.json) and save it in your project as `public/.well-known/ai-catalog.json`. Then deploy. On Next.js and most other frameworks, `public/` is served from the top of your site. If the file ever changes, download it again from the same link and deploy.
3. **Check it.** Open your site's address with `/.well-known/ai-catalog.json` on the end. You should see the file.
4. **Connect your AI app.** Add a connection with the address `https://mcp.ai-with-me.com`, the same way as on [Connecting each app](connecting-each-app.md). Sign in with your email and press Allow. The Allow screen says who is signed in.

That address is for your AI app. Open it in a browser and it takes you to your account page, the one in step 1.

## What the file does

The file tells AI apps and tools that look for it where your memory service is: AI With Me. It names no person and no account.

It doesn't connect your site to anyone, and it doesn't prove who owns anything. An app reaches your notes only after you sign in to AI With Me and press Allow, and you can disconnect it there at any time.

## Watching it on Vercel

Vercel shows the requests for this one file and nothing else, because your AI apps talk to AI With Me directly. To see which apps are connected, open [your AI With Me account](https://mcp.ai-with-me.com/account).

For keeping your notes on your computer, see [Notes on your computer](notes-on-your-computer.md).
