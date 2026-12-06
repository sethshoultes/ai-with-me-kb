---
title: Questions
summary: Short answers on multisite, Site Health's checks, reaching your own computer, and what MCP and OAuth mean.
page_level: public
topics: [questions, troubleshooting, wordpress]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/
reviewed: 2026-12-06
status: current
---

# Questions

Short answers to questions that don't need a page of their own.

## Does it work on a multisite network?

No. AI With Me is for a single WordPress site. On a multisite network it won't activate, and it tells you so.

## The connection fails. What now?

Go to Tools > Site Health in WordPress. AI With Me adds two checks there. They tell you if your host is blocking the sign-in your AI app sends, or if your site's sign-in details can't be found, and what to change. [How connecting works](how-connecting-works.md) has more on an app that waits forever.

## Can an AI app reach something on my own computer, not my WordPress site?

That's what [home-mcp-bridge](https://github.com/sethshoultes/home-mcp-bridge) is for. It's a separate project that sets up your own computer so an AI app can reach its tools, behind a sign-in. So far it's tested with Claude. AI With Me is for a WordPress site on the internet.

## What are MCP and OAuth?

You don't need either word to use AI With Me.

- **MCP** is the shared way AI apps connect to other services. A connector is one of those connections.
- **OAuth** is the sign-in step, where your own site asks you to press Allow.
