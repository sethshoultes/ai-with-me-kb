---
title: Your reports
summary: When something goes wrong in your AI app, tell it "report it". Your reports, and where each one stands, are on your account page.
page_level: public
topics: [reports, feedback, support, account]
sources:
  - sethshoultes/ai-with-me-dev#203
  - sethshoultes/ai-with-me-dev#205
  - sethshoultes/ai-with-me-cloud:src/feedback.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/pages.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/cron.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/pages.ts@e5071afd
reviewed: 2026-12-08
status: current
---

# Your reports

A tool failed, or your AI app told you something wrong? You don't have to find a form. Tell your AI app **"report it"**. It sends us a short report, and you can see it on your account page.

## How to report

In the chat where it went wrong, say "report it", and add what happened if you like. Your app sends the report for you. It says what kind of problem it was: a tool failed, a wrong answer, a missing tool, something unexpected, or being stuck.

If your app wants to include part of the conversation, it asks you first. Only what you OK is sent, and we keep that part for 90 days. Anything that looks like a password or a key is taken out before it's kept.

Reporting is free. It doesn't count against your daily actions. Each account can send up to 20 reports a day.

## Where to find them

Sign in at [mcp.ai-with-me.com/account](https://mcp.ai-with-me.com/account), open the **Account** tab, and look for **Your reports**. The newest is at the top. Each one shows what kind of problem it was, where it stands, its report number, the day, and which app sent it.

There's nothing you need to do with them. They're for your records.

## What the three statuses mean

- **Received:** we have it, and it's on our list to look at.
- **Known issue:** we know about this problem and are working on it.
- **Fixed:** it's been fixed.

## A report from someone else's AI

If you've let an outside AI connect to your memory, it can send reports too, up to 3 a day of its own. Those are marked as from someone else's AI, with the name it gave itself. If you didn't expect it, disconnect it under **Your AI apps** on your account page.
