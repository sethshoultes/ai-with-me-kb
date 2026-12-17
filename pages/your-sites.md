---
title: Your sites
summary: Add the websites you run to your AI With Me account, check each one is yours, let a WordPress site use your account's memory, and remove a site.
page_level: public
topics: [account, sites, wordpress, memory]
sources:
  - sethshoultes/ai-with-me-cloud:src/sites.ts
  - sethshoultes/ai-with-me-cloud:src/pages.ts (sitesHtml, siteCode, joinAsk, SITE_CHECK_WORDS)
  - sethshoultes/ai-with-me-cloud:migrations/0041_sites.sql
  - sethshoultes/ai-with-me-memory-dev:src/Account.php (Memory 0.2.15)
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-07-multi-site-design.md
  - sethshoultes/ai-with-me-dev#275
reviewed: 2026-12-17
status: current
---

# Your sites

Your AI With Me account can list every website you run. Your AI apps can then see which sites you have, and a WordPress site can use your account's memory instead of keeping a separate one.

You'll find the list under **Your sites** on the Account tab of your account page.

## What the list shows

Each site has its name, its address, whether it runs WordPress, and **Checked** or **Not checked yet**. A checked site also shows the day it was last seen. Every site has **Remove**.

A site's name comes from the site itself, so it's only a label. Nothing on the account page trusts it.

Your own AI apps can ask for the list. Apps from outside your account, automation services and agents never see it.

## Adding a site without WordPress

This is for a Vercel site, Cloudflare Pages, GitHub Pages or any simple static site.

1. Under **Your sites**, type the site's address (like `example.com` or `example.com/blog`) and press **Add**.
2. You get a code to put on your site. It works once, and runs out after a day.
3. Open the file `/.well-known/ai-catalog.json` on your site. If it isn't there yet, ask your AI app to set up your AI With Me address first. Paste the line inside the AI With Me card, in the part called "data", and publish your site.
4. Back on your account page, press **Check now** next to the site. When it says **Checked**, you can delete the line.

If the check fails, the page says why: the code isn't on the site yet, it doesn't match (press **New code**), the file couldn't be read, or the code ran out. You can press Check now a few times an hour.

## Adding a WordPress site

You need the AI With Me plugin and its Memory add-on on the site, and you need to be an administrator there.

1. In WordPress, open **AI With Me**, then the **Memory** tab, and press **Join my AI With Me account**.
2. Sign in to your account. The page asks "Add (your site) to your account?" and names the WordPress user who pressed Join: that user will be you on that site. Press **Add this site** only if that's you.
3. You're sent back to WordPress, which says "Joined. AI With Me will check this site in a minute." The site shows as Checked once it has.

Adding a site doesn't give it your notes. That's a separate step.

## Letting a WordPress site use your memory

Memory is off for a site until you turn it on on your account page.

1. Under **Your sites**, find the checked WordPress site and open **Let this site use my memory**.
2. It reaches your **Public** notes. Tick **Also let it reach my Private notes** only if you'd trust everyone who runs the site with them.
3. Press **Use my memory here**.

Only the WordPress user who joined the site uses your account's memory. Everyone else on the site keeps the site's own memory, and team notes stay on the site.

AI With Me can't tell which person on a site is calling. So anyone who runs the site, or breaks into it, can reach every note you let it use. The Public or Private choice is the real limit.

To stop, open **Change what this site can reach** and press **Stop letting this site use my memory**. Your notes stay in your account.

## Removing a site

Press **Remove** next to it. The site loses its access straight away, and any call it's already making is refused. Your notes aren't deleted: they're yours. The site's own memory isn't changed either.

On the WordPress side, the Memory tab shows "Your AI With Me account no longer has this site." Press Join there to add it again. An administrator can also press **Leave** on the Memory tab to take the site out from WordPress.

Deleting your account removes every site from it.

## Related

- [How connecting works](how-connecting-works.md)
- [AI With Me on a Vercel site](vercel-site.md)
- [Add-ons](add-ons.md)
