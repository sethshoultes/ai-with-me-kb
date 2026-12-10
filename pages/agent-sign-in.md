---
title: Agent sign-in
summary: An add-on that lets an AI agent you approve sign in to your WordPress site with a one-time link sent to its own email address.
page_level: public
topics: [agents, sign-in, add-ons, security]
sources:
  - sethshoultes/ai-with-me-dev#97
  - sethshoultes/ai-with-me-agent-login-dev#1
  - sethshoultes/ai-with-me-agent-login-dev#10
  - sethshoultes/ai-with-me-agent-login-dev:docs/design.md@2db32d0ef76c234f279c0a5af9b9d338fee9a90c
  - sethshoultes/ai-with-me-agent-login-dev:README.md@2db32d0ef76c234f279c0a5af9b9d338fee9a90c
  - https://ai-with-me.com/add-ons/agent-sign-in/
  - https://ai-with-me.com/add-ons/
  - sethshoultes/ai-with-me-skills#8
reviewed: 2026-12-07
status: current
---

# Agent sign-in

Most people never need this. If you use Claude, ChatGPT or another AI app through AI With Me, the app connects to your site once, as you, and that's all it needs.

Agent sign-in is for one case: an AI agent that opens your site in its own browser and signs in the way a person would. An AI agent is a program that works on its own, not a chat you type into. If you have one, and it has an email inbox of its own, this add-on gives it a safe way in.

## How it works for you

1. Install AI With Me, then the Agent sign-in add-on from [ai-with-me.com/add-ons](https://ai-with-me.com/add-ons/). It needs AI With Me 0.4.17 or newer.
2. In WordPress, open the AI With Me menu, then More, then Agent sign-in. You need to be an administrator, because approving an agent creates a user.
3. Type the agent's own email address. Use an inbox the AI itself reads, not yours. Whoever can read that inbox can sign in.
4. Pick a role, which is what the agent is allowed to do, and press Approve. The page says in a sentence what each role can do. Pick the smallest one that gets the job done.
5. Tell the agent to ask for a sign-in link on your login page. The link goes to its inbox.

## How it works for the agent

On your login page, the agent picks "AI agent? Email me a sign-in link" and types its address. Everyone who asks gets the same answer, approved or not, so nobody can use the form to find out which addresses are approved.

The link works once, for 15 minutes. Opening it doesn't sign anyone in. The agent presses a "Sign in" button on the page it opens. That way a mail scanner that opens links on its own can't use the link up.

An agent never has a password. It can't sign in with one, reset one, or use an app password. When it needs to sign in again, it asks for a new link.

## Staying in control

- **Revoke any time.** One button signs the agent out everywhere at once, voids its links and takes its role away. Its user and its posts stay.
- **Every sign-in is recorded,** along with approvals, revokes and refused links. The page shows the last 30 days.
- **The email can't change.** To use a new address, revoke the agent and approve a new one.
- **Turning the add-on off** takes every agent's role away until you turn it back on.
- **Can your site send mail?** The page has a check for that. "Send a test" emails you a link to confirm your site can reach your inbox. It also warns you if your site's scheduled tasks aren't running, since links can't go out without them.

## Things to know

- If you use the Two Factor plugin, exempt agent users from it, or the agent stops at its prompt.
- It doesn't work on a multisite network, which is a WordPress setup with many sites under one login.
- It's a separate add-on. AI With Me works the same without it.
