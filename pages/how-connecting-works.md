---
title: How connecting works
summary: How you connect your AI app to your WordPress site, what the Allow screen asks you, how to reconnect or disconnect an app, and what to do when an app can't find how to sign in.
page_level: public
topics: [connect, allow-screen, apps, reconnect, troubleshooting]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/connect/ (read 2026-12-06)
  - https://ai-with-me.com/connect/one-try/ (read 2026-12-06)
  - https://ai-with-me.com/docs/ (read 2026-12-06)
  - https://ai-with-me.com/docs/find/ (read 2026-12-06)
  - sethshoultes/ai-with-me:src/OAuth/Consent.php@8bd87cc
  - sethshoultes/ai-with-me:readme.txt@8bd87cc
  - sethshoultes/ai-with-me-dev#113
  - sethshoultes/ai-with-me:src/Admin/Health.php@6e246fe
  - sethshoultes/ai-with-me-dev#191
  - sethshoultes/ai-with-me-site#158 (the Pro-plan read-only line removed, as in ai-with-me-kb#42)
  - sethshoultes/ai-with-me-dev#196
  - sethshoultes/ai-with-me-dev#229
  - sethshoultes/ai-with-me-dev#230
  - sethshoultes/ai-with-me-dev#233
  - sethshoultes/ai-with-me-dev#243
  - https://ai-with-me.com/updates/ai-with-me-0.4.13.zip (src/Admin/Connections.php, read 2026-12-07)
  - sethshoultes/ai-with-me-dev:src/Admin/Menu.php@785d7d83
  - sethshoultes/ai-with-me-dev:src/Admin/Menu.php@06a1f1d (0.4.18)
  - sethshoultes/ai-with-me-dev:readme.txt@06a1f1d (0.4.18 changelog)
  - https://ai-with-me.com/download/ (read 2026-12-17)
  - sethshoultes/ai-with-me-dev#228
  - sethshoultes/ai-with-me-dev:src/OAuth/Expiry.php@57fe2ef8 (0.4.19)
  - sethshoultes/ai-with-me-dev:src/Admin/Connections.php@57fe2ef8 (0.4.19)
reviewed: 2026-12-17
status: current
---

# How connecting works

You connect each AI app once. After that, it can leave drafts and, with Memory, keep notes for you.

## What you need

- WordPress 6.9 or newer, on PHP 8.1 or newer, as a single site (not a multisite network).
- AI With Me, from [ai-with-me.com/download](https://ai-with-me.com/download/), plus the free MCP Adapter plugin from WordPress.org, which lets AI apps talk to WordPress.
- A public address that starts with https. Your AI app reaches your site over the internet, so a site that lives only on your computer won't work.

## The three steps

1. **Copy it.** In WordPress, open the AI With Me menu. **Your AI apps** opens with one message to give your AI app, naming your site's address: press **Copy** and paste it into the app, and the app walks you through the rest. Or pick your app below it for its own steps, with the address and its own Copy button. To start from a phone, scan the QR code there to open the steps with the address ready. Lost it? See [Finding your address](#finding-your-address) below.
2. **Paste it into your app** as a custom connector. A connector is how an AI app links to another service. Paste only that address. Never type a Client ID, which is a code some apps ask for.
3. **Sign in and press Allow.** The app sends you to your own site. Sign in with your normal WordPress login, and you'll see the Allow screen.

Use your usual browser. If the app opens its own browser and your sign-in page won't load, open the link it shows yourself.

Sign in the usual way. Don't use a password reset to get in, because changing a password disconnects your AI apps. If you got a reset email, you don't need it. If you can't sign in, ask your site's administrator to set you up with a new password, then connect again.

[Connecting each app](connecting-each-app.md) has the steps for ChatGPT, Claude, Claude Code, Codex, Gemini, Grok and Muse. Any app that lets you add your own connector can connect. Muse connects from your computer, not your phone. [OpenAI's help page](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt) says which ChatGPT plans can add one.

## Finding your address

Lost the address to paste? Go to [mcp.ai-with-me.com/find](https://mcp.ai-with-me.com/find), type your site's address, like example.com or example.com/blog, and press Find. Your site needs AI With Me 0.4.2 or newer and an https address.

Your own browser asks your site for its AI With Me address, which AI With Me keeps in a small public file on your site, at `/.well-known/ai-catalog.json`. Our server never sees the address you type, and keeps nothing.

- **When the address is on your own site,** or is AI With Me's own mcp.ai-with-me.com, it shows with a Copy button. Paste it into your AI app, then sign in on your site and press Allow.
- **If your site points somewhere else,** the page names that place and gives no Copy button. Don't connect to it unless you know it.
- **If it can't find AI With Me,** check the address and update AI With Me to 0.4.2 or newer, or copy the address from the AI With Me menu in WordPress instead.

The page only tells you the address your site gives out. It doesn't prove the site is yours, or that it's safe: anyone can type any address. The Allow screen on your own site is where you check, because that's where you sign in and read whose name the app will act as.

## What you see on the Allow screen

- **Who's connecting.** "Claude wants to work on yoursite.com", then "Signed in as" and your name. Read that name before you press Allow: the app will act as that person. If it isn't you, say an old administrator login your browser kept, press **Not you?**. It signs you out and brings you back to the same Allow screen once you sign in as the right person. Or press **Deny**, and nothing is connected.
- **What it may do.** Write drafts (you publish them), Publish its own posts (like an Author), Edit anything (like an Editor), or Everything I can do (like an Administrator). Anything above your own role is greyed out. An app can never do more than you can. The first time, it suggests Publish its own posts, and publishing stays off until you press Let it publish under Your AI apps. After that, it starts on whatever you picked last time. You can change it later under **May do**, next to the app under Your AI apps.
- **Which notes it can see**, when Memory is on: Public (ticked to start), Private (unticked), and Team if your site has team memory. See [Note levels](note-levels.md).
- **What it can use.** Each tool it gets, with a warning for any that can change or remove things.
- **The app's name and where it sends you back.** Only press Allow if you just started connecting an app yourself.

Publishing is a separate switch for each app, and it starts off. To turn it on, the person who connected the app presses **Let it publish** next to it under Your AI apps. If the button isn't there on an app you connected, check that **May do** isn't set to Drafts only. **Stop publishing** on the same row turns it off again: the app goes back to leaving drafts, and posts it already published or scheduled stay as they are. An administrator can switch publishing off for the whole site on the Settings tab.

## After you connect

Under Your AI apps in the AI With Me menu, each app's row says whose account it works as: "Acts as you" on your own apps, or the person's name on someone else's, with the login and role after it, like "Acts as you (jane, Author)". It also says whether it can publish. You can change what an app may do later there: pick under **May do** and press **Save**. Nothing saves until you press Save, and Save stays grey until something changed.

## Reconnecting an app

Reconnect ends an app's connection so it signs in again, and you get the Allow screen. Use it to give an app memory or new tools, or to choose again what it may do and who it acts as. Your notes stay.

Each of your own apps has **Reconnect** on its row under Your AI apps. When AI With Me gets new tools, an app you connected earlier doesn't have them yet, and its row says **Reconnect to add** and the tools' names instead.

1. Press **Reconnect** (or **Reconnect to add …**). A question opens on the page. Press the button inside it. This ends that connection.
2. Use AI With Me in the app again. It should ask you to sign in. If it doesn't, remove its connector in the app and add it again with your address.
3. Sign in, and read the "Signed in as" name. If it isn't the person the app should act as, press **Not you?** and sign in as them; you come back to the same Allow screen. Then pick what it may do and which notes it can see, and press Allow.

Only the person an app acts as can reconnect it. On someone else's app you see a line like "Connected by Jane. Only Jane can reconnect it.", with no button.

**If an app acts as the wrong person,** say an administrator login your browser kept, Reconnect fixes that too: on the Allow screen, press **Not you?** and sign in as the right person (step 3).

## When a connection stops working

An app's connection keeps working as long as you use it. If an app goes 30 days without using AI With Me, its connection stops, and your notes stay. Using the app again within those 30 days starts the count over.

In the week before that, the app's row under Your AI apps says when, under "Last used": "Stops working on (the day) unless (the app) is used before then." AI With Me also emails the person the app acts as, a week before and again a day before, with a link to the app under Your AI apps. Use the app before that day to keep it, or press Reconnect (see above).

Once it has stopped, the row says "Stopped working on (the day). Reconnect to use (the app) again." for 30 days, and one more email says so. Press **Reconnect**, then use AI With Me in the app and sign in as usual.

An administrator can turn these emails off under AI With Me, Settings: clear **Email me before an AI app's connection stops working** and press **Save settings**. The lines under Your AI apps still show.

## Disconnecting an app

Open the AI With Me menu, find the app under Your AI apps, and press Disconnect next to it. A question opens on the page, with **Yes, disconnect** and **Cancel**. Press Yes, disconnect. Its access stops at once, and your notes stay. If you connected an app more than once, disconnect each one; when several connections share one app registration, the question says how many it ends.

- **Changing or resetting your password** disconnects all your AI apps too. Each one asks you to connect again.
- **If you delete a user,** or take away their editing rights, their connections stop working straight away.
- **Administrators** can see and disconnect every connection. Everyone else sees only their own.

## When the app waits forever

Some hosts block the hidden address AI apps use to find your site's sign-in, CloudPanel's standard setup among them. When that happens, Your AI apps says "Connecting an app will wait until this is fixed", with the fix under How to fix it, and Tools > Site Health says "AI apps cannot find how to sign in". The steps, including CloudPanel's, are in [If AI apps can't find how to sign in](installing-and-updating.md#if-ai-apps-cant-find-how-to-sign-in).
