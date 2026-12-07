---
title: Your Link in Bio page
summary: A public page of your links, with its own address, that your AI app makes and keeps up to date, on the $10 and $20 plans. It's being built and isn't switched on yet.
page_level: public
topics: [link-in-bio, pages, plans, ai-apps, reports]
sources:
  - sethshoultes/ai-with-me-dev#240
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-07-hosted-pages-design.md@3c330e3b65aad60f48a6b174cdc123822344ea28
  - sethshoultes/ai-with-me-cloud:tools/pages.tools.json@7593306
  - sethshoultes/ai-with-me-cloud:src/linkpage/store.ts@7593306
  - sethshoultes/ai-with-me-cloud:src/linkpage/state.ts@7593306
  - sethshoultes/ai-with-me-cloud:src/linkpage/report.ts@7593306
  - sethshoultes/ai-with-me-cloud:src/linkpage/model.ts@7593306
  - sethshoultes/ai-with-me-cloud:src/linkpage/names.ts@7593306
  - sethshoultes/ai-with-me-cloud:src/linkpage/tools.ts@7593306
  - sethshoultes/ai-with-me-cloud:src/linkpage/render.ts@7593306
  - sethshoultes/ai-with-me-cloud:src/pages.ts@7593306
  - sethshoultes/ai-with-me-cloud:src/mail.ts@7593306
reviewed: 2026-12-07
status: current
---

# Your Link in Bio page

**This isn't switched on yet.** It's being built, and no page is served until it launches. This page says how it will work, and will say when you can use it.

## What it is

A Link in Bio page is one public page with your name, a short bio and your links. You put its address in your social profiles, so people can find everything you do in one place.

Your AI app makes the page and keeps it up to date. You tell it what to change, and it changes it. Each page has its own address, `<your-name>.pages.ai-with-me.com`. It comes with the $10 and $20 plans, one page per account.

## What goes on it

Only what you or your AI app put there:

- **a name,** which is the page's address: 3 to 30 lowercase letters, numbers and single hyphens. Names that look like a bank, a big brand or AI With Me itself are refused. You can rename a page 3 times in 30 days.
- **a title** of up to 60 characters, and **a bio** of up to 280;
- **a picture:** your initials on a colour, or one emoji;
- **a look:** plain, paper, night, garden or ocean;
- **up to 30 links,** each with a label. Every link is an https address.

Nothing from your memory goes on the page by itself. Your notes stay in your memory, Private and Public alike.

## How a page gets made

You turn on Link in Bio for an AI app, under **AI apps** on your account page. Only the apps you turn it on for can change and publish your page.

Then, in a chat with it:

1. **It sets up the page:** the name, title, picture and look.
2. **It adds your links,** one at a time.
3. **It publishes.** Until then, nothing is public. You can preview the page on your account page first.

Later changes work the same way. Your app edits, then publishes, and the version people see stays up until the new one is ready.

## What waits for a person

Some changes wait for a person at AI With Me to check them before they go up, usually within a day:

- your first page;
- a new name;
- a new link, or a changed one;
- a new title, until your page has had its first check and 30 days with no report.

Why: a page on our address could be used to trick people, for example a fake login page under a name that looks like a bank's. A person looking first stops that. While a change waits, your app can tell you what's waiting and why, and the page people see stays as it was.

Other changes, like a new bio, usually go up straight away. A few words always get a person's look, wherever they appear.

## The Report link

Every page has a **Report this page** link at the bottom. Anyone can use it, without an account, to say what's wrong. They pick one reason from a short list. We keep that reason and nothing else: no name, no email address, no words they typed.

A report of phishing (a page trying to get people's passwords or card details) takes the page down at once, unless a person at AI With Me already checked the version it shows. Every other report goes to a person to look at.

## Taking it offline

Ask your app to take your page offline, and it's gone on the next view. You can publish it again later. You can take it offline on any plan, even after your plan has ended.

## When your plan ends

- **Your plan runs out, or you move to a plan without pages:** your page stays up for 30 days, and we email you to say when it goes offline. Then it's offline.
- **A refund or a dispute:** your page goes offline at once.
- **90 days after it goes offline,** the page is deleted. Its name then waits 90 days before anyone else can take it.
- **Your plan comes back** before the page is deleted: it goes live again.

## Still being built

- **Download my page.** It's planned to give you your page as HTML and as JSON, so you can put it up on your own site: GitHub Pages, Cloudflare Pages or WordPress. The download isn't built yet.
- **Notes on your page.** It's planned that your app can copy a note onto your page, but only after you confirm it while signed in to your account. A copy is a copy: changing the note later won't change the page.
- **Search engines.** Every page asks search engines not to list it for now. Letting you choose is planned.

## Still being decided

- When it switches on.
