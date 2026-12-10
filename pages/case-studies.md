---
title: Case studies
summary: A free add-on that lets your AI app turn one sentence about a job and a video into a draft blog post. You publish it, and your published jobs show on your site as a list of cards and as related jobs.
page_level: public
topics: [add-ons, case-studies, video, blog, drafts]
sources:
  - sethshoultes/ai-with-me-dev#402
  - sethshoultes/ai-with-me-dev#413
  - sethshoultes/ai-with-me-case-studies-dev:tools/case-studies.tools.json
  - sethshoultes/ai-with-me-case-studies-dev:blocks/video-case-study/block.json
reviewed: 2026-12-10
status: current
---

# Case studies

You did a good job today, and you filmed it. Case studies is a free add-on for AI With Me that turns that moment into a blog post. Tell your AI app about the job in one sentence, give it the video, and it writes a draft. You read it, and you decide whether it goes live.

## What your app writes

Every case study is a blog post with the same simple layout, made from one block called "Video case study":

- **The video:** a YouTube link, or a video in your Media Library.
- **What happened:** the problem that brought the customer in.
- **What was done:** the fix.
- **The expert's take:** a line from the person who knows the work best.
- **The place:** the town or area of the job.
- **A short write-up**, if you want more than those three lines.

Your theme sets the colours and fonts. The video shows as a plain cover with a play button, and nothing loads from YouTube until a visitor presses it.

## Asking your app for one

1. Install and activate the add-on from [our add-ons page](https://ai-with-me.com/add-ons/). It needs AI With Me 0.4.16 or newer.
2. An administrator switches it on in the AI With Me menu, on the Settings tab.
3. Connect your AI app again, so it gets the new tools.
4. Put the video on YouTube or in your Media Library. Your app can't upload it for you.
5. Ask in your own words, for example:

   > Add a case study for the broken-spring job in Northside. Here's the video: https://www.youtube.com/shorts/…
   > The door stopped halfway, the technician replaced both springs, and the take is that a door that feels heavy to lift is an early warning sign.

Your app saves a draft and gives you a preview link.

## You publish. Always.

Your app never publishes a case study, even if you've let it publish other posts. You read the draft, change what you like, and press Publish yourself.

Your app can keep editing a case study while it's a draft. Once you've added your own paragraphs in WordPress, it leaves the post alone and you edit it there. Every change your app makes is listed in the AI With Me menu, under More, and you can undo any of them.

## How published jobs show on your site

- **A list of cards.** Add the "Case study list" block to any page. Visitors see your case studies as cards, two across on a wide screen and one at a time on a phone, in a row that scrolls sideways with Previous and Next buttons. You choose a short label, a heading, a line of introduction and a banner, which place to show, how many (up to 12), and newest or oldest first.
- **Related jobs.** A case study's own page shows up to four other jobs beside it, jobs from the same place first. On a phone they sit below the job. With a keyboard, a card scrolls fully into view when it gets focus.

On a block theme, a related job opens in place, and the browser's Back and Forward buttons still work. On a classic theme, or on a job page with a comment form, it opens as a normal page.

Only published case studies without a password appear in lists and Related jobs.

## Places

The town you give a job shows on the published case study. While it's a draft, it shows nowhere. Places have no pages of their own on your site. They only decide which jobs a list shows and which come first in Related jobs.

## Updates

From version 0.2.1, the add-on updates itself through AI With Me. If your site is on 0.1.0 or 0.2.0, install the newest version by hand once (see [Installing and updating](installing-and-updating.md)), and after that it looks after itself.

## Membership and paywall sites

If a membership or paywall plugin locks your posts, pass this to whoever built your site. For developers: the plugin should hook `ai_with_me_case_studies_is_public`, so a locked case study stays out of lists, Related jobs and a related job opened in place.

See [What your app can do](what-your-app-can-do.md) for how connections and their permissions work.
