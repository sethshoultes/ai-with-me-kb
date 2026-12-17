---
title: Tasks on your WordPress site
summary: A free add-on that keeps your to-do list on your own WordPress site, so every AI app you connect adds to and reads the same list.
page_level: public
topics: [add-ons, tasks, wordpress, to-do]
sources:
  - sethshoultes/ai-with-me-dev#257
  - sethshoultes/ai-with-me-tasks-dev:tools/tasks.tools.json
  - sethshoultes/ai-with-me-tasks-dev:src/Tools.php
  - sethshoultes/ai-with-me-tasks-dev:src/Rules.php
reviewed: 2026-12-17
status: current
---

# Tasks on your WordPress site

Say "add call the plumber to my list" to any AI app you've connected, and ask "what's on my list?" from any of them later. With the Tasks add-on, that list is kept on your own WordPress site, so every app reads and changes the same one.

## Setting it up

1. Install and activate the add-on from [our add-ons page](https://ai-with-me.com/add-ons/). It needs AI With Me 0.4.14 or newer.
2. An administrator switches Tasks on in the AI With Me menu, on the Settings tab. It starts switched off.
3. Connect your AI app again, so it gets the new tools. The Allow screen lists Tasks among what the app may do. There's no separate box to tick: every app you allow can use your tasks, at the note levels you let it see (Public, Private).

## What your app can do

- **Add a task**, with notes, a list name, a due date and a repeat if you want them. Ask: "Add 'renew the domain' for the 20th."
- **List your tasks**: open ones, done ones, or what's due today or this week. Ask: "What's due this week?"
- **Change a task.** Ask: "Move the domain renewal to Monday."
- **Check one off.** A repeating task moves to its next date instead. Ask: "Mark the plumber call done."
- **Delete one.** Your app has to say you agreed, and it's told to ask you first.

## Good to know

- Each person keeps their own tasks, up to 900, done ones included. Delete done tasks to make room.
- There are no reminders on WordPress yet. On AI With Me's hosted service, a task can email you a reminder.
- Tasks update the same way AI With Me does. See [Installing and updating](installing-and-updating.md).
