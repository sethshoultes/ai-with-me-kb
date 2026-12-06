# AI With Me knowledge base

This is where AI With Me writes down what it is, how it works, and what it costs. It's one place for all of it, readable by you and by your AI app.

Every page says where its facts come from, and the date someone last checked it against them. If a page and the product ever disagree, the page is wrong, and we fix the page.

For now the pages live here on GitHub. Later, ai-with-me.com will show the same pages, and AI apps will be able to read them there too.

## The pages

| Page | What it covers |
|---|---|
| [What AI With Me is](pages/what-ai-with-me-is.md) | What it does for you today, and where it's going |
| [How connecting works](pages/how-connecting-works.md) | Connecting your AI app to your site, and what the Allow screen asks |
| [Note levels](pages/note-levels.md) | Private and Public notes, and which of your apps sees which |
| [Team memory](pages/team-memory.md) | Notes and skills your whole team's AI apps share, approved by a person |
| [Pricing and services](pages/pricing-and-services.md) | What's free, what the paid plans add, and what is still being decided |
| [The settings switch](pages/settings-switch.md) | Letting an AI app you trust switch AI With Me's features off for you |
| [Agent sign-in](pages/agent-sign-in.md) | Letting an AI agent you approve sign in with a one-time email link |
| [Saving notes by WhatsApp](pages/whatsapp.md) | Texting a note to your memory (being built) |
| [The board, and feedback and reports](pages/board-and-feedback.md) | Asking, sharing, voting, and telling us when something breaks (designed) |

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
