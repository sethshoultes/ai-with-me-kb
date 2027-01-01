---
title: Connecting each app
summary: The steps for connecting ChatGPT, Claude, Claude Code, Codex, Gemini, Grok or Muse to your WordPress site, so it can leave drafts for you to review.
page_level: public
topics: [connect, apps, chatgpt, claude, codex, gemini, grok, muse]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/connect/
  - https://ai-with-me.com/connect/one-try/
  - sethshoultes/ai-with-me-skills:claude-code/skills/ai-with-me-install-claude-code/SKILL.md@30b40120e
  - sethshoultes/ai-with-me-skills:codex/ai-with-me-install-codex/SKILL.md@30b40120e
  - sethshoultes/ai-with-me-skills:vscode/ai-with-me-install-vscode/SKILL.md@30b40120e
  - sethshoultes/ai-with-me-cloud:src/oauth/levels.ts@e6dc81d31
  - sethshoultes/ai-with-me-dev:src/Admin/Steps.php@785d7d83
  - sethshoultes/ai-with-me-dev:src/Admin/Menu.php@785d7d83
  - sethshoultes/ai-with-me-site#158 (ChatGPT's Add menu and form, seen 2026-12-26)
  - sethshoultes/ai-with-me-cloud#332 (Claude's and Grok's menus, seen on the web 2026-12-08)
  - sethshoultes/ai-with-me-cloud#334 (the live ChatGPT retries and tail, 2026-12-17)
reviewed: 2026-12-17
status: current
---

# Connecting each app

Connect ChatGPT, Claude, Claude Code, Codex, Gemini, Grok or Muse to your WordPress site, and it can leave drafts for you to review.

The general steps, what you need, and what the Allow screen asks are on [How connecting works](how-connecting-works.md). This page has what's different in each app.

## Before you start

Install two plugins on your WordPress site:

- **AI With Me.** [Download it](https://ai-with-me.com/download/) or get it [on GitHub](https://github.com/sethshoultes/ai-with-me).
- **The [MCP Adapter](https://wordpress.org/plugins/mcp-adapter/)** from WordPress.org, which lets AI apps talk to WordPress.

Then open the AI With Me menu, pick your app under Connect an AI app, and press **Copy address**. That's the address you paste in every step below.

These are the same steps AI With Me shows on its own Connect an AI app page in WordPress, except ChatGPT's, Claude's and Grok's, which are newer here. Each app changes its screens now and then. If a button has a different name when you get there, follow the app's own help page.

## ChatGPT

We opened the screens in steps 1 to 3 on a ChatGPT Business workspace on 26 December 2026. We haven't tried Plus or Pro.

1. In ChatGPT, on the web, open [Plugins](https://chatgpt.com/plugins). Press **Add**, then **Add custom MCP server**.
2. Type AI With Me as the name. Under Connection, paste your address into **Server URL**. Leave Authentication on OAuth.
3. Read the warning, tick **I understand and want to continue**, then press **Create as a plugin**.
4. Follow what ChatGPT shows next. We haven't seen those screens yet. When you're asked to sign in to your site, sign in and you'll see an Allow screen. Pick what ChatGPT may do.

[OpenAI's help page](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt) says which plans can do this, and has the details.

**If ChatGPT says "Unknown tool"** when it saves or looks up a note, ChatGPT turned the call down itself. The request never reaches your site or your account, so nothing is saved. Try removing AI With Me from ChatGPT's apps, then add it again with the same address and press Allow. Pressing Refresh tools on its own didn't help when we tried it (2026-12-17, with ChatGPT connected to an AI With Me account), and we haven't yet confirmed that adding it again does. If it still happens after that, tell OpenAI's support: the call never leaves ChatGPT.

## Claude

We last saw these menus on 8 December 2026, on the web.

1. In Claude, on the web, open Settings, then Connectors. The page is headed Your plugins. Click **Add**, then **Add custom connector**.
2. Paste your address.
3. Sign in to your site and you'll see an Allow screen. Pick what Claude may do. Once it's added on the web, it shows in the Claude phone app too.

[Anthropic's help page on custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) lists the plans that can use them.

Or let Claude walk you through it: [download the skill](https://ai-with-me.com/skills/ai-with-me-install-claude-ai.zip), then in Claude open Customize > Skills, press "+", choose "Create skill", then "Upload a skill". [Anthropic's help page on skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) says which plans can use them.

## Claude Code

1. In your terminal, type this, then a space, then your address:

   ```
   claude mcp add --transport http ai-with-me
   ```

2. In Claude Code, run `/mcp` (a command you type inside Claude Code) and pick ai-with-me.
3. Sign in to your site and you'll see an Allow screen. Pick what Claude Code may do.

[Anthropic's help page on Claude Code](https://code.claude.com/docs/en/mcp) has the details. Our skills are free and open, in [ai-with-me-skills on GitHub](https://github.com/sethshoultes/ai-with-me-skills).

## Codex

1. In your terminal, type this, then a space, then paste your address:

   ```
   codex mcp add ai-with-me --url
   ```

2. Run this. A browser opens your site: sign in and you'll see an Allow screen.

   ```
   codex mcp login ai-with-me
   ```

3. Pick what Codex may do. Done. Then start a new Codex session.

To have Codex walk you through it instead, save [its skill](https://ai-with-me.com/.well-known/agent-skills/ai-with-me-install-codex/SKILL.md) in this folder: `~/.codex/skills/ai-with-me-install-codex/`

[OpenAI's help page on Codex](https://developers.openai.com/codex/mcp) has the details.

## Gemini

1. On gemini.google.com, open Apps, then add a custom app with your address.
2. Sign in to your site and you'll see an Allow screen.
3. Pick what Gemini may do. Done. Add it on the web: it then shows in the Gemini phone app too.

Gemini needs a personal Google account in the US. Work and school accounts can't add it. On Gemini Enterprise, your admin can.

## Grok

We last saw these menus on 8 December 2026, on the web.

1. On grok.com, on the web, click **+** in the message box, then **Add connector**, then **Add a custom connector**.
2. Type AI With Me as the name. Paste your address into **Server URL**, then click **Add MCP**.
3. Sign in to your site and you'll see an Allow screen. Pick what Grok may do. Done.

## Muse

Muse is the AI app from Meta. Add AI With Me in Muse **on your computer**.

1. In Muse, ask: "Create a custom connector for" and then your address.
2. Muse opens your site. Sign in, and you'll see an Allow screen.
3. Read the name, pick what Muse may do, and press Allow. Done.

See Meta's [announcement](https://about.fb.com/news/2026/09/introducing-muse-small-business/) and its [help page on Connectors](https://www.meta.com/help/artificial-intelligence/1687253048996149/).

### If Muse doesn't connect

- **It asks for a Client ID.** You're on the "Add custom connector" screen in Muse on your phone. That screen can't finish connecting to AI With Me. Close it without typing anything, and do the steps above on your computer.
- **It says it can't open the page.** Open the link yourself, in the browser you normally use. If Muse gives you no link, remove the connector in Muse, press Disconnect next to it under Your AI apps on your site, and ask Muse again.
- **You want to start fresh.** Muse treats your address with a slash at the end, or with `?rev=1` added, as the same connector. Remove the connector in Muse's settings, disconnect it on your site under Your AI apps in the AI With Me menu, and then add it again.
- **Muse is missing tools, like memory.** Its row under Your AI apps says Reconnect to add. See [Reconnecting an app](how-connecting-works.md#reconnecting-an-app).

## Other apps and editors

Any other AI app works the same way: pick it on Connect an AI app, paste the address, sign in on your own site, read the name, and press Allow.

Using VS Code or Cursor? Our skills set those up too: see [ai-with-me-skills on GitHub](https://github.com/sethshoultes/ai-with-me-skills). Or type one line in a terminal, with no experience needed: see [Add AI With Me from a terminal](add-it-to-an-app.md).

No WordPress site, but a site on Vercel? See [AI With Me on a Vercel site](vercel-site.md).

## Connecting to your AI With Me account instead

If your memory lives in your AI With Me account, not on a WordPress site, every app above connects the same way with one change: the address is `https://mcp.ai-with-me.com`, and you sign in with your email and the code it sends you, not your WordPress login.

For apps you set up from a terminal:

- **Claude Code:** `claude mcp add --transport http ai-with-me https://mcp.ai-with-me.com`, then `claude mcp login ai-with-me`.
- **Codex:** `codex mcp add ai-with-me --url https://mcp.ai-with-me.com`, then `codex mcp login ai-with-me`.
- **VS Code:** `code --add-mcp '{"name":"ai-with-me","type":"http","url":"https://mcp.ai-with-me.com"}'`. VS Code opens the sign-in page when it starts the server.

Each one opens your browser to sign in with your email and press Allow.

## Then ask for a draft

Tell your AI app your idea for a post. It leaves a draft on your site and gives you a link. Open it, read it, change what you like, and publish it yourself in WordPress.

It writes drafts by default. To have an app you connected publish for you, open the AI With Me menu, find the app under Your AI apps, and press **Let it publish**. Only the person who connected an app can do this. Each app's row says whether it can publish. An administrator can switch publishing off for the whole site on the Settings tab.

To stop an app, open the AI With Me menu on your site, find it under Your AI apps, and press **Disconnect**. If an app's row says Reconnect to add, see [Reconnecting an app](how-connecting-works.md#reconnecting-an-app).
