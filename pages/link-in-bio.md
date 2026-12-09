---
title: Your Link in Bio page
summary: A public page of your links, with its own aiwithme.link address, that your AI app makes and keeps up to date, on the $10 and $20 plans, monthly or yearly.
page_level: public
topics: [link-in-bio, pages, plans, ai-apps, reports]
sources:
  - sethshoultes/ai-with-me-dev#240
  - sethshoultes/ai-with-me-dev#386
  - sethshoultes/ai-with-me-dev#388
  - sethshoultes/ai-with-me-dev#393
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-07-hosted-pages-design.md@3c330e3b65aad60f48a6b174cdc123822344ea28
  - sethshoultes/ai-with-me-cloud#222
  - sethshoultes/ai-with-me-cloud#227
  - sethshoultes/ai-with-me-cloud#364
  - sethshoultes/ai-with-me-cloud#369
  - sethshoultes/ai-with-me-cloud#372
  - sethshoultes/ai-with-me-cloud#377
  - sethshoultes/ai-with-me-cloud#378
  - sethshoultes/ai-with-me-cloud#380
  - sethshoultes/ai-with-me-cloud:tools/pages.tools.json@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/tools.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/state.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/review.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/store.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/photo.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/words.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/changes.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/account.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/report.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/model.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/names.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/render.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/preview.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/linkpage/ops.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/pages.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/mail.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/pages-worker.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/billing/plans.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:pages/wrangler.toml@b20e9d270
  - sethshoultes/ai-with-me-cloud:migrations/0043_page_strikes.sql@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/decisions/normalise.ts@b20e9d270
  - sethshoultes/ai-with-me-cloud:src/github/connect.ts@b20e9d270
  - https://<name>.aiwithme.link/ (the deployed pages Worker, read 2026-12-07)
reviewed: 2026-12-09
status: current
---

# Your Link in Bio page

## What it is

You've got links all over the place: your shop, your videos, your newsletter. A Link in Bio page puts them behind one address you can put in your social profiles, so people find everything in one place.

Your AI app makes the page and keeps it up to date. You tell it what to change, and it does. Each page lives at `<your-name>.aiwithme.link`. It comes with the $10 and $20 plans, monthly or yearly, one page per account.

## What goes on it

Only what you or your AI app put there:

- **a name,** which is the page's address: 3 to 30 lowercase letters, numbers and single hyphens. Names that look like a bank, a big brand or AI With Me itself are refused. You can rename a page 3 times in 30 days.
- **a title** of up to 60 characters, and **a bio** of up to 280;
- **a picture:** your initials on a colour, one emoji, or a photo you give your AI app (below);
- **a look:** plain, paper, night, garden or ocean;
- **up to 30 items:** links, each with a label and a web address, and copies of notes or recipes you chose.

Nothing from your memory goes on the page by itself, Private or Public. A note goes on it only as a copy you agreed to and then confirmed (below).

A page can't use hidden characters, or a word that mixes ordinary letters with look-alikes from another alphabet, or a word spelled with spaces between its letters. Writing in another alphabet isn't refused. If your page has one of these, your app is told which part, and you retype it.

## A photo as your picture

Give your AI app a photo and it can use it as your page's picture, shown small and round at the top:

- a square JPEG, PNG or WebP, up to 45 KB; about 256 pixels wide is plenty;
- the right way up, as it should look. If a phone photo might be sideways, send an upright copy;
- a still photo. A photo that moves isn't taken, and neither is one more than 1,024 pixels wide or tall.

We take the location and camera details out of the photo before we keep it. A new photo goes up when you say yes to it in the chat, after looking at the preview.

## How a page gets made

You turn on Link in Bio for an AI app, under **AI apps** on your account page. Only the apps you turn it on for can change and publish your page.

Then, in a chat with it:

1. **It sets up the page:** the name, title, picture and look.
2. **It adds your links,** one at a time.
3. **It publishes.** Until then, nothing is public. You can preview the page on your account page first.

When you publish your first page, we check it automatically. If the check has nothing to flag, your page goes up straight away. If it flags something, or can't run, a person on our team looks at it first. A person also looks at every first page that has a photo, a copied note or recipe, or words often used to trick people, like a bank's name or "password". If the check can't read something on your page, a person looks. The check is a first look, not a stamp of approval.

Every publish that changes your page sends you an email, with a link that takes the page offline in case it wasn't you.

## Later changes, with your yes

Once a person on our team has looked at your page, later changes are yours to approve, in the chat. Your app edits the page, shows you the preview, and asks. When you say yes, it publishes, and the change goes up at once. The version people see stays up until then.

If your page went up on the automatic check alone, no person has looked at it yet. Your next change waits for a person to look. Once a person has, your yes works as above.

Changed your mind while a change waits? Ask your app to withdraw it. A waiting edit is dropped and the page people see stays up; a first page goes back to a draft, keeping its words.

## Copying a note onto your page

Your app can copy one of your notes onto your page, up to 1,000 characters:

1. **It shows you the note's exact words and asks.** It copies the note only if you say yes.
2. **It gives the copy its own title.** Until you confirm the copy, the title is all anyone sees of it, your app and our reviewers included.
3. **You confirm it.** Your app shows you the copy word for word in the chat, and your yes there confirms it as it publishes. You can also confirm it, signed in, on your account page. Only then can it go public.

A copy is a copy. Changing or forgetting the note later doesn't change your page. To change what the page says, your app edits the page.

## What waits for a person

Your yes in the chat doesn't publish a change at once on these pages. The change waits for a person on our team:

- a page reported in the last 30 days;
- a page our team has taken down before, or any page on an account with a take-down;
- a page that went up on the automatic check alone, until a person has looked at it once.

If our team declines a change, your yes can't push that same change through. For a day after, your yes can't publish any change to the page. Reword it: a day after the decline your yes works again, and until then your app can publish it without your yes, where it gets the usual checks.

If your app publishes without your yes, some changes wait for a person: a new name, a new or changed link, a link to a new website, and, until your page has had a person's look and 30 days with no report, a new title. So do words often used to trick people, like a bank's or a big brand's name, or "password", "log in" or "gift card". A new photo waits for your yes in the chat. While a change waits, the page people see stays as it was.

Why we look: a page on our address could be used to trick people, for example a fake login page under a name that looks like a bank's. So we check pages, and a person looks at the ones that matter most.

## Recent changes, and going back

Your account page lists the recent changes to your page, newest first: when, who made it (you, our team, or the AI app by name), and what changed.

If a change went up that you didn't want, use **Go back to the previous live version** there. It puts back the version the last publish replaced, and publishes it like any other change: live at once, or checked by our team first if it needs it.

## The Report link

Every page has a **Report this page** link at the bottom. Anyone can use it, without an account, to say what's wrong. They pick one reason from a short list. We keep only that reason. Nothing about them is stored with it: no name, no email address, no words they typed.

A report of phishing (a page trying to get people's passwords or card details) takes the page down at once, unless a person on our team already checked the version it shows. Every other report goes to a person to look at.

If our team takes your page down, we remember it against your email address, in a scrambled form we can't turn back into the address. A take-down for phishing or a scam ends publishing from your account at once. Any other take-down counts too, and the second one ends it. The count stays if you delete your account and sign up again with the same address. If we undo a take-down as a mistake, it no longer counts.

## Taking it offline

Ask your app to take your page offline, and it's gone on the next view. You can publish it again later, and it keeps its photo. You can take it offline on any plan, even after your plan has ended.

## Search engines

A page asks search engines not to list it until you turn on **Let search engines list my page**, on your account page under **AI apps**. Your AI app can't turn it on for you. Turn it off and search engines stop listing the page, though a listing can take a while to go.

While it's on, search engines only ever see a version a person on our team checked. A change you publish with your yes goes up for visitors at once, and the listing follows once a person has checked it. Until then, search engines keep the version they last checked. A page that went up on the automatic check alone isn't listed until a person has looked at it.

A page isn't listed while it isn't showing, while our team's take-down of it stands, or while your plan has ended. Downloads and the preview are never listed.

## Download your page

Your page is yours. On your account page, under **AI apps**, you can download it as a web page file (HTML) to put up on your own site, or as a plain data file (JSON) of its words and links. The web page file has no Report link, and your photo is inside it. You can download it whatever state the page is in, offline included.

## When your plan ends

- **Your plan runs out, or you move to a plan without pages:** your page stays up for 30 days, and we email you to say when it goes offline. Then it's offline.
- **A refund or a dispute:** your page goes offline at once.
- **90 days after it goes offline,** the page is deleted, with its photo. Until then you can still download it. Its name then waits 90 days before anyone else can take it.
- **Your plan comes back** before the page is deleted: it goes live again.
