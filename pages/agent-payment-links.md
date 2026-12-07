---
title: Payment links from an AI agent
summary: An AI agent you connect can send you a Stripe link to upgrade your plan, only if you tick that box. Nothing is charged unless you open the link and pay. Test mode for now.
page_level: public
topics: [agents, payments, plans, account]
sources:
  - sethshoultes/herdos#4642
  - sethshoultes/ai-with-me-cloud:src/agent.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/billing/checkout.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/billing/stripe.ts@a1b6c5d
  - sethshoultes/ai-with-me-cloud:src/pages.ts@a1b6c5d
reviewed: 2026-12-07
status: current
---

# Payment links from an AI agent

**Test mode for now.** Payment links run on Stripe's test setup today, so no real card is charged. This page will say when they go live.

An AI agent is a program that works on its own for you. If you connect one to your AI With Me account, you can let it send you a link to upgrade your plan, so you can say "sort out my plan" and get a link back.

## What it can and can't do

- **It can** make a Stripe link for one of our plans and send it to you.
- **It can't** pay for you, see your card, change the price, or pick an amount. The price comes from our plan list, never from the agent.
- **Nothing is charged unless you open the link and pay** on Stripe's own page. The agent's message says so: "Open this link to pay. Nothing is charged until you do."
- If you already have a paid plan, it can't make a new link. Changing your plan happens on your billing page, which only you can open, signed in.
- An account gets at most 3 links a day.

For what each plan costs and includes, see [Pricing and services](pricing-and-services.md).

## Turning it on

It's off unless you tick it. When an agent connects to your account, the page asks what it may do, one box each:

- **Read and save your Public notes.** Public notes are the ones any of your own AI apps can see, never the internet.
- **Make payment links for your plan.** "The agent can send you a Stripe link to upgrade your plan. Nothing is charged unless you open it and pay."

Ticking the first never ticks the second.

## Turning it off

Open [your account](https://mcp.ai-with-me.com/account), go to the **AI apps** tab, and disconnect the agent. Each agent's line says exactly what it can do, such as "It can read and save your Public notes only, and make payment links for your plan."

To keep the agent but stop the payment links, disconnect it, then connect it again and leave **Make payment links for your plan** unticked.
