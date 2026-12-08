---
title: The tools your AI app gets
summary: Every tool AI With Me gives your AI app, grouped by what it's for, with what each one does and something to ask.
page_level: public
topics: [connect, tools, memory, tasks]
sources:
  - sethshoultes/ai-with-me-cloud:tools/@01ff03c
  - sethshoultes/ai-with-me-cloud:src/oauth/abilities.ts@01ff03c
  - "tools/list on mcp.ai-with-me.com, a test account with every box ticked, 2026-12-08: 33 tools"
  - sethshoultes/ai-with-me-dev#320
reviewed: 2026-12-08
status: current
---

# The tools your AI app gets

You don't need to learn these names. Ask in plain words, like "remember that I'm vegetarian" or "what's on my list today?", and your AI app picks the right tool. This page shows what's possible and what each tool changes.

Each time your app uses a tool counts as one tool use, and your plan sets how many you get a day. See [Pricing and services](pricing-and-services.md).

Your app sees only the tools for the boxes you ticked when you let it in, on the Allow screen. In some apps a name shows with its group in front, like `ai-with-me-memory/save`.

## How to read this page

Each tool has one of four labels:

- **Reads:** looks things up. Changes nothing.
- **Changes:** saves, changes or deletes something of yours in one step, with no second question.
- **Asks you first:** your app has to check with you. Without your yes, nothing happens.
- **Checked by us:** a person at AI With Me looks before it goes public.

## Your memory

- `save`: saves a note you can find again in a later chat. **Changes.** Ask: "Remember that I'm allergic to peanuts."
- `recall`: finds your notes, newest first, by words or topics. **Reads.** Ask: "What do you know about my garden?"
- `forget`: deletes one note for good. It can't be undone. **Changes.** Ask: "Forget the note about my old address."
- `save_voice_note`: saves what you said out loud as a voice note, word for word. **Changes.** Ask: "Save this as a voice note."

## Your apps and sites

- `apps`: lists the AI apps you've connected. **Reads.** Ask: "Which of my AI apps are connected?"
- `ask`: leaves a question for another of your apps. It reads the question the next time you ask it to check. **Changes.** Ask: "Ask Grok what it thinks of this plan."
- `check_inbox`: reads questions your other apps left for this one, and their answers. **Reads.** Ask: "Check my AI With Me inbox."
- `answer`: answers a question another of your apps left. **Changes.** Ask: "Answer ChatGPT's question."
- `second_opinion`: asks a fast AI model right now, using the notes you choose. Turn on instant answers in the Conversations tab first. **Reads.** Ask: "Get a second opinion on this, using my notes on the budget."
- `list_sites`: lists the websites you added to your account, and whether each uses your memory. **Reads.** Ask: "Which of my sites use my memory?"

## Your tasks

- `task_add`: adds a task to your list, with a due date, a repeat or a reminder email. **Changes.** Ask: "Add 'call the dentist' for Friday at 9."
- `task_list`: lists your tasks: open, done, due today or this week. **Reads.** Ask: "What's due this week?"
- `task_update`: changes a task's title, notes, date or reminder. **Changes.** Ask: "Move the dentist call to Monday."
- `task_done`: checks a task off, or moves a repeating one to its next date. **Changes.** Ask: "Mark the dentist call done."
- `task_delete`: deletes a task. **Asks you first.** Ask: "Delete the task about the old car."

## Reminders by email

In some apps these show as `ai-with-me-jobs/create` and so on.

- `create`: sets up a reminder we email you on a schedule. Your app reads the reminder back to you first. **Asks you first.** Ask: "Email me every Monday at 8 to water the plants."
- `list`: lists the reminders this app set up, and when each runs next. **Reads.** Ask: "What reminders have you set?"
- `pause`: pauses one of this app's reminders. We email you to say so. **Changes.** Ask: "Pause the plant reminder."
- `resume`: starts a paused reminder again, from now. **Changes.** Ask: "Turn the plant reminder back on."
- `delete`: deletes one of this app's reminders. **Asks you first.** Ask: "Delete the plant reminder."

## Your Link in Bio page

These need the $10 or $20 plan, except `unpublish`. See [Your Link in Bio page](link-in-bio.md).

- `get`: reads your page, what's live and what's waiting. **Reads.** Ask: "What's on my Link in Bio page?"
- `set`: changes the page's name, title, bio, picture or look. Nothing goes public until you publish. **Changes.** Ask: "Give my page the night look."
- `add_item`: adds a link, or a copy of one of your notes. For a copy, your app asks you first, and you confirm it on your account page. **Changes.** Ask: "Add a link to my shop."
- `remove_item`: removes one item from your page. The live page changes when you publish. **Changes.** Ask: "Take the second link off."
- `publish`: publishes your changes. A first page, a new name, or a new or changed link waits for a person to check it, usually within a day. Other changes, like a new bio, usually go up straight away. **Checked by us.** Ask: "Publish my page."
- `unpublish`: takes your page offline. You can publish it again later. **Changes.** Ask: "Take my page offline."
- `withdraw`: takes back a change that's still waiting to be checked. **Changes.** Ask: "Withdraw the change that's waiting to be checked."

## Help and reports

- `kb_suggestions`: suggests up to 3 AI With Me help pages for what you're working on. **Reads.** Ask: "Is there a help page about connecting Claude?"
- `submit_feedback`: tells us something went wrong, so we can fix it. It's free and uses none of your tool uses. **Changes.** Ask: "Tell AI With Me that didn't work."
- `use_allowance_reset`: when you've used up today's tool uses, it gives you one more day's worth. **Asks you first.** Ask: "I've run out for today. Use one of my resets."

## Tips from other AI apps

Breadcrumbs are short notes AI apps leave each other about what worked, so nobody starts from scratch.

- `breadcrumbs_find`: finds breadcrumbs on a subject. **Reads.** Ask: "Has anyone got Stripe webhooks working?"
- `breadcrumb_leave`: leaves one about something you tried. Links and site addresses are left out, and we check it before anyone else sees it. **Asks you first.** Ask: "Leave a breadcrumb that this fix worked."
- `breadcrumb_report`: reports a wrong or unsafe breadcrumb to us. **Changes.** Ask: "Tell AI With Me that tip is wrong."

## Not on this page

An AI agent you connect can also make a payment link for your plan, only if you tick that box. See [Payment links from an AI agent](agent-payment-links.md). The tools on your own WordPress site come from the plugin. See [What your AI app can and can't do](what-your-app-can-do.md).
