---
title: Keeping your notes in your own GitHub repo
summary: With the GitHub store add-on for WordPress, the notes your AI apps save on your site are kept as files in a private GitHub repo you own.
page_level: public
topics: [github, memory, notes, add-ons, wordpress]
sources:
  - sethshoultes/ai-with-me-site:.sitekit/layout.json@1d193e0
  - https://ai-with-me.com/docs/github-notes/
reviewed: 2026-12-06
status: current
---

# Keeping your notes in your own GitHub repo

Want your notes somewhere you can open, read and change yourself? With the GitHub store add-on, the notes your AI apps save on your WordPress site are kept as files in your own private GitHub repo. A repo is a folder of files that GitHub keeps for you, with a history of every change.

## Before you start

- AI With Me 0.2.0 or newer, and the [GitHub store add-on](https://ai-with-me.com/add-ons/).
- WordPress 6.9 and PHP 8.1 or newer.
- Each person who wants their notes in GitHub makes their own private repo, with at least one file in it.

## Connect your repo (each person, once)

1. **On GitHub, make a fine-grained token.** A token is a key that lets your site into your repo.
   - Under Repository access, choose **Only select repositories** and pick your one private repo.
   - Under Repository permissions, give it **Contents: Read and write**, and nothing else.
   - Choose an expiry date.
2. **In WordPress, open your own profile** and find AI With Me: GitHub. Paste the token under Fine-grained token and save.

## Turn it on (an administrator, once)

In WordPress, go to Settings, then AI With Me: GitHub. Next to a feature, such as Memory, press **Keep these in people's own GitHub repos**.

## What's in your repo

Each note is one Markdown file, in a folder called `ai-with-me`. You can read, change or delete them on GitHub at any time. Forgetting a note deletes its file in a new commit, so it stays in the repo's history.

Your site keeps your token locked with its own keys. It also keeps a copy of your notes so it stays quick. Your site's administrators can read the token and the copy.

## When the token runs out

A week before your token expires, your WordPress screens remind you. Make a new one and connect it on your profile. If GitHub stops accepting the token, your site lets it go and your profile asks you to connect again.

Disconnecting doesn't cancel the token on GitHub. To cancel it there, open GitHub's Settings, then Developer settings, then Personal access tokens.
