---
title: The settings switch
summary: A switch, off unless you turn it on, that lets an AI app you trust switch AI With Me's own features off for you, with every change listed and undoable.
page_level: public
topics: [settings, features, safety, admin]
sources:
  - sethshoultes/ai-with-me-dev#177
  - sethshoultes/ai-with-me-dev#183
  - sethshoultes/ai-with-me-dev#198
  - sethshoultes/ai-with-me-dev#208
  - sethshoultes/ai-with-me-dev:docs/superpowers/specs/2026-12-06-settings-through-the-connection-design.md@3786f715e8730d5e53004bc763bcca7bdfe9d310
  - https://ai-with-me.com/updates/ai-with-me.json
  - sethshoultes/ai-with-me-dev:src/Admin/Menu.php@785d7d83
  - sethshoultes/ai-with-me-dev:src/Plugin.php@785d7d83
reviewed: 2026-12-08
status: current
---

# The settings switch

Say you're chatting with your AI app and you want it to stop adding images to your site. With the settings switch on, you can just tell it: "Turn the images feature off." It does, and you can undo it in one click.

Without the switch, which is how every site starts, an AI app can't change AI With Me's settings at all. You change them by hand in WordPress.

## What an app can do with it

Only one thing: switch AI With Me's own features **off**. Those are Read, Drafts, Images, and Categories and tags.

It can't:

- switch any feature on, so one app can never turn something back on for another;
- touch Publishing, or the settings switch itself;
- touch WordPress's own settings, users, roles, plugins or themes, or other apps;
- change where your notes are kept.

Switching a feature off turns it off for every app on your site. That's the one way this can hurt, so it's bounded: at most 20 changes an hour across your whole site, and every change can be undone.

## How you turn it on

It takes two steps, both by hand, and both by an administrator.

1. **For the site.** In the AI With Me menu, on the Settings tab, switch on Changing settings. It's off until you do.
2. **For one app.** Under Your AI apps, next to that app, press "Let it change settings". Only the person the app acts as can press it, and only when the app acts as an administrator.

Connecting an app never turns this on. The screen where you approve a new app only tells you it can't change settings unless you turn that on later.

To stop, press "Stop" next to the app. Any administrator can. If the app's role drops below administrator, it stops on its own.

## Seeing and undoing changes

Every change is listed under More, in "Undo a settings change by an AI": which app, acting as whom, what changed and when. The app's name is shown in quotes as the name it gave itself, so an app can't pass itself off as WordPress or as us.

Undo switches the feature back on for every app that approved it, and the page says so before it does. If the setting changed again since, undo leaves it alone and tells you why. Disconnecting an app doesn't undo its changes. They stay until you undo them.

## When you can use it

It's built, and it comes with AI With Me 0.4.5. The version you can download today is 0.4.4, so you can't use it yet. This page will say when 0.4.5 is out.

## Coming after that

In 0.4.5, an app's row can show no switch with no reason given, when you're not the one who can turn it on. We've decided the page should say who can, and that the list of changes should show "No changes yet" instead of hiding when it's empty. Both are planned for 0.4.6.
