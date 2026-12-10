---
title: Case studies
summary: A free add-on that turns one sentence and a video into a draft blog post about a job, through the AI app you already connected, then shows your published jobs as a list and with related jobs.
page_level: public
topics: [add-ons, case-studies, video, blog, drafts]
sources:
  - sethshoultes/ai-with-me-dev#402
  - sethshoultes/ai-with-me-dev#413
  - sethshoultes/ai-with-me-case-studies-dev:tools/case-studies.tools.json
  - sethshoultes/ai-with-me-case-studies-dev:blocks/video-case-study/block.json
reviewed: 2026-12-09
status: draft
---

# Case studies

Case studies is a free add-on for AI With Me. It adds one block, "Video case study", and lets your AI app write a blog post about a job you did, built around a short video of it. You tell your app about the job, give it the video, and it saves a draft for you to check.

## What a case study holds

- **The video:** a YouTube link, or a video in your Media Library.
- **What happened:** the problem that brought the customer in.
- **What was done:** the fix.
- **The expert's take:** a line from the person who knows the work best.
- **A location:** the town or area, so case studies can be grouped by place later.
- **A short write-up**, if you want more than the three parts.

Your theme sets the colours and fonts. The video shows as a plain cover with a play button, and nothing loads from YouTube until a visitor presses it.

## Asking your app for one

After you install and activate it, an administrator switches it on in the AI With Me menu, on the Settings tab. Then connect your AI app again with Case studies ticked, so it gets the new tools. Then ask in your own words, for example:

> Add a case study for the broken-spring job in Northside. Here's the video: https://www.youtube.com/shorts/…
> The door stopped halfway, the technician replaced both springs, and the take is that a heavy door is an early warning sign.

Your app saves a draft and gives you its preview link. It never publishes: you read it, change what you like, and publish it yourself, or ask your app to once you've seen it.

## Videos

Your app can't upload a video for you. Put it on YouTube or in your Media Library first, then give your app the link or tell it which video it is.

## Changing a draft

Your app can change a case study while it's still a draft. Once you've added your own paragraphs in WordPress, or published it, your app leaves it alone and you edit it there. Every change your app makes shows under **More**, where you can undo it.

## Showing your case studies

From version 0.2.1:

- **A list of them.** Add the "Case study list" block to any page. It shows your published case studies as cards, two across on a wide screen and one at a time on a phone. When there are more than fit, the row scrolls sideways, with Previous and Next buttons. You can give it a short label above the heading, a heading, a line of introduction and a banner. You can also show only one location, choose how many to show (up to 12), and choose newest or oldest first.
- **Related jobs beside each one.** A case study's own page shows the job with a Related jobs column: up to four others, the same location first. On a phone, Related sits below the job and scrolls sideways.
- **Opening a related job in place.** On a block theme, clicking a related job swaps it into the page without a full reload, and the browser's Back and Forward buttons still work. On a classic theme, which draws its own title, date and links around the post, it opens as a normal page. If anything on the page belongs to the post, such as a comment form, the link opens as a normal page instead. With JavaScript off, every card and related job is still an ordinary link.
- **Locations stay private until a job is published.** A draft's location never appears in a list or in Related jobs. Locations have no public pages of their own: they choose which jobs a list shows and which come first in Related jobs.

Only published posts without a password show up anywhere.

## Membership and paywall sites

A membership or paywall plugin that locks posts should hook `ai_with_me_case_studies_is_public`, so a locked case study stays out of lists, Related jobs and the in-place view. The filter is checked as a signed-out visitor would see the site, so a member's visit never shows a locked case study to anyone else.

See [Add-ons](add-ons.md) for installing and updating, and [What your app can do](what-your-app-can-do.md) for how connections and their permissions work.
