---
title: WebMCP for your site
summary: A free npm package that hands your site's real tools to an AI agent in the browser, through the WebMCP API, with nothing new on your server.
page_level: public
topics: [webmcp, connect, developers, npm, browser]
sources:
  - sethshoultes/ai-with-me-cloud#359
  - sethshoultes/ai-with-me-cloud:webmcp/README.md
  - https://www.npmjs.com/package/ai-with-me-webmcp
reviewed: 2026-12-09
status: current
---

# WebMCP for your site

An AI agent working in someone's browser can fill in your forms the slow way, by reading the page. With WebMCP, your page tells the agent which tools it has, such as "find opening hours" or "book a visit", and the agent calls them directly. `ai-with-me-webmcp` is a free npm package that does this for any site, with nothing new running on your server.

## Five lines in a page

```js
import { registerTools } from "ai-with-me-webmcp";

registerTools([{ name: "find_hours", description: "Opening hours for a branch", endpoint: "/api/hours",
  annotations: { readOnlyHint: true },
  inputSchema: { type: "object", properties: { branch: { type: "string" } }, required: ["branch"] } }]);
```

Each tool posts the agent's input as JSON to its `endpoint`, the same address your form already sends to. Your endpoint's answer goes back to the agent as text. When it answers with an error status, the agent sees your message and can try again.

## What it does and doesn't add

- **Only browsers with WebMCP see the tools.** Other browsers get nothing, and the page works as before. There is no polyfill.
- **Nothing new on your server.** No endpoint, no key. The tools use the endpoints you already have.
- **Every tool says what kind it is.** `readOnlyHint: true` for a tool that only reads, and `consequentialHint: true` for one that writes or sends, so the browser can ask the person first.

## On a static site

After your site's build, one line adds the script to the pages you list:

```
npx ai-with-me-webmcp <built-dir> --config webmcp.json
```

The config names your site's address, the pages, your tools, and your WebMCP origin-trial token from Chrome. The package page on npm shows the whole config, every field, and how a site with no built HTML serves the same script from its own route.

It's free, under GPL-2.0-or-later.
