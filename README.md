# AI With Me knowledge base

This is where AI With Me writes down what it is, how it works, and what it costs. It's one place for all of it, readable by you and by your AI app.

Every page says where its facts come from, and the date someone last checked it against them. If a page and the product ever disagree, the page is wrong, and we fix the page.

For now the pages live here on GitHub. Later, ai-with-me.com will show the same pages, and AI apps will be able to read them there too.

## The pages

| Page | What it covers |
|---|---|
| [What AI With Me is](pages/what-ai-with-me-is.md) | What it does for you today, and where it's going |
| [How AI With Me fits together](pages/ontology.json) | Every part, where it stands and how they connect. The file is the source; the page on ai-with-me.com is made from it |
| [Installing and updating](pages/installing-and-updating.md) | What your site needs, how to install AI With Me, how updates arrive, and what to do when AI apps can't find how to sign in (CloudPanel included) |
| [How connecting works](pages/how-connecting-works.md) | Connecting your AI app to your site, what the Allow screen asks, and disconnecting |
| [Connecting your AI to your WordPress site, by chat](pages/connect-your-ai-by-chat.md) | Your AI reads your site, sets up your memory and connects itself, including Agent sign-in |
| [Connecting each app](pages/connecting-each-app.md) | The steps for ChatGPT, Claude, Claude Code, Codex, Gemini, Grok and Muse |
| [AI With Me on a Vercel site](pages/vercel-site.md) | Using AI With Me with no WordPress, on a site hosted on Vercel |
| [Your sites](pages/your-sites.md) | Adding the websites you run to your account, checking them, letting a WordPress site use your memory, and removing a site |
| [What your AI app can and can't do](pages/what-your-app-can-do.md) | Drafts, publishing and its undo list, and what's out of reach |
| [Recipes and playbooks](pages/recipes-and-playbooks.md) | Ready-made jobs your AI app runs by name, from notes into a draft post to a week of posts, each leaving drafts |
| [The tools your AI app gets](pages/tools.md) | Every tool, grouped by what it's for, with what it does and something to ask |
| [What leaves your site](pages/what-leaves-your-site.md) | The three times AI With Me reaches outside your site, and what it keeps |
| [Add-ons](pages/add-ons.md) | Memory, the post-type store and the other add-ons |
| [Case studies](pages/case-studies.md) | A free add-on: your AI app turns a job and its video into a draft post, and your published jobs show as cards and related jobs |
| [Tasks on your WordPress site](pages/tasks-on-wordpress.md) | A free add-on: your to-do list on your own site, the same list for every AI app you connect |
| [Where your notes live, and what AI With Me keeps](pages/words-and-trust.md) | What AI With Me keeps, what stays behind when you forget or delete, and what each word on your account means |
| [Your AIs can ask each other](pages/your-ais-can-ask-each-other.md) | One AI app leaves a question for another and reads the answer later, the Conversations tab, and someone else's AI |
| [Note levels](pages/note-levels.md) | Private and Public notes, and which of your apps sees which |
| [Team memory](pages/team-memory.md) | Notes and skills your whole team's AI apps share, approved by a person |
| [Legacy: what you keep and who may ask](pages/legacy.md) | The notes you keep for the people you name, your trustee, the review, a death report's 30 days, and a short note on asking |
| [Asking about someone's Legacy](pages/legacy-asking.md) | For a person someone named: connect your own AI app, sign in with the address the email came to, ask one question at a time, and what each answer means |
| [Notes on GitHub](pages/notes-on-github.md) | Keeping your notes in a private GitHub repository you own |
| [Notes on your computer](pages/notes-on-your-computer.md) | Keeping your notes on your own computer |
| [Your notes are plain files](pages/your-notes-are-plain-files.md) | What a note file looks like, where to find it, changing one yourself, and the public format for other tools |
| [Add AI With Me from a terminal](pages/add-it-to-an-app.md) | One line in a terminal connects Claude Code, Codex, Cursor or VS Code |
| [WebMCP for your site](pages/webmcp.md) | A free npm package that hands your site's tools to an AI agent in the browser |
| [Saving an email as a note](pages/email-in.md) | Forwarding an email to your own private address to keep it |
| [Importing notes](pages/importing-notes.md) | Bringing in what another AI app already knows about you |
| [Build a site on GitHub Pages](pages/site-on-github-pages.md) | Your first website, with a memory that follows you to every site and app |
| [Build a site on Cloudflare Pages](pages/site-on-cloudflare-pages.md) | Your first website by drag and drop, with a memory that follows you |
| [Build a site on Vercel](pages/site-on-vercel.md) | Your first website with one Deploy button, with a memory that follows you |
| [Moving between a static site and WordPress](pages/static-site-and-wordpress.md) | Going from a simple site to WordPress, or back, with your memory |
| [Pricing and services](pages/pricing-and-services.md) | What's free, what the paid plans add, and what is still being decided |
| [The settings switch](pages/settings-switch.md) | Letting an AI app you trust switch AI With Me's features off for you |
| [Agent sign-in](pages/agent-sign-in.md) | Letting an AI agent you approve sign in with a one-time email link |
| [Saving notes by WhatsApp](pages/whatsapp.md) | Texting a note to your memory (no WhatsApp number connected yet) |
| [Your reports](pages/your-reports.md) | Telling your AI app "report it", and where each report stands |
| [Your Link in Bio page](pages/link-in-bio.md) | A public page of your links, at `<your-name>.aiwithme.link`, that your AI app keeps up to date |
| [Payment links from an AI agent](pages/agent-payment-links.md) | What an agent can and can't do with payment links (test mode for now) |
| [The board, and feedback and reports](pages/board-and-feedback.md) | Asking, sharing, voting, and telling us when something breaks (designed) |
| [Questions](pages/questions.md) | Multisite, Site Health, home-mcp-bridge, and what MCP and OAuth mean |

## The map for agents

`pages/ontology.json` is the one source for what each part of AI With Me is, where it stands (live, off, hidden or building), what the code calls it, how it connects to the others and which files make it real. AI apps and agents ground on it; it is served at https://ai-with-me.com/ontology.json, and the page "How AI With Me fits together" is made from it. A change that adds or changes a kind of thing updates this file in the same pull request.

More pages are on the way. Each one goes in this table when it's added.

## How a page is written

Each page is one Markdown file in `pages/`. It starts with a short header:

```yaml
---
title: Pricing and services
summary: What's free, what the paid plans add, and what is still being decided.
page_level: public
topics: [pricing, plans, memory]
sources:
  - sethshoultes/ai-with-me-dev#197
reviewed: 2026-12-06
status: current
---
```

- **`page_level`** says who can read it. Everything in this repo is `public`. Pages for signed-in or paying members will live somewhere private, once membership exists.
- **`sources`** lists the issues, pull requests and design documents the page rests on. **A page with no sources doesn't go in.**
- **`reviewed`** is the date someone last checked the page against its sources.
- **`status`** is `current`, `under review` or `retired`. A retired page is kept, not deleted.

## How it stays current

1. **A decision changes its page in the same step.** When a decision is made, the page that covers it is updated before anything else acts on it.
2. **A page that may be out of date says so.** If any of a page's sources changed after its `reviewed` date, the page is marked "Under review: what this rests on changed on <date>" until someone checks it and updates `reviewed`.
3. **Nothing is guessed.** If something hasn't been decided yet, the page says "being decided" instead of filling the gap.

## Suggesting a change

Suggestions will go on the AI With Me board, which has been designed and isn't open yet. You'll be signed in there. An accepted suggestion becomes a change to a page here, and the page lists it in its sources.

The design this follows is sethshoultes/ai-with-me-dev#202.
