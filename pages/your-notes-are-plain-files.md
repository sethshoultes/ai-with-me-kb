---
title: Your notes are plain files
summary: In a GitHub repo or on your computer, each note is one text file you can open, edit and take with you. The format is public, so other tools can use it too.
page_level: public
topics: [notes, memory, github, computer, format]
sources:
  - sethshoultes/ai-with-me:docs/note-format.md@4715831
  - sethshoultes/ai-with-me-dev#140
  - sethshoultes/ai-with-me-cloud:src/notefile.ts@cff3ab3
  - sethshoultes/ai-with-me-cloud:src/stores/rules.ts@cff3ab3
  - sethshoultes/ai-with-me-cloud:connector/README.md@cff3ab3
  - https://ai-with-me.com/updates/ai-with-me-store-github-0.1.3.zip
reviewed: 2026-12-26
status: current
---

# Your notes are plain files

When you keep your notes [in a GitHub repo](notes-on-github.md) or [on your computer](notes-on-your-computer.md), each note is one small text file. (A repo is a folder of files that GitHub keeps for you.) You can open a note in any text editor, change it, or copy it somewhere else. You don't need AI With Me to read it.

Notes kept in your WordPress site's own database aren't files, so this page doesn't cover them.

## What a note looks like

```
---
id: "3f2b8c1e-9a4d-4e6f-b1c2-5d7e8f9a0b1c"
owner: 1
topics: ["garden","tomatoes"]
source: "Claude"
level: "private"
created: "2026-12-06 09:30:00"
updated: "2026-12-06 09:30:00"
---
Plant the tomatoes after the last frost, around mid-May.
```

The lines between the two `---` marks say what the note is about, which app saved it, who may see it and when it was saved. Everything below the second `---` is the note itself. You can ignore `id` and `owner`: AI With Me uses them to keep track of the note.

## Where to find them

- **In your GitHub repo:** open `ai-with-me`, then `ai-with-me-memory`, and keep opening folders until you reach `memory`.
- **On a Mac:** in Finder, press Shift, Command and G, paste `~/Library/Application Support/AI With Me/store/ai-with-me` and press Return. Then keep opening folders until you reach `memory`.
- **On Linux:** open `~/.config/ai-with-me/store/ai-with-me`, then keep opening folders until you reach `memory`.

Each file's name is the note's `id`, a long code, with `.md` at the end. To find one note:

- **On GitHub,** search your repo for a word from the note. A note saved a moment ago may not show up yet.
- **On your computer,** sort the `memory` folder by date changed, newest first. Then open the files from around the day you saved the note.

## Changing a note yourself

1. Open the file and change the words below the second `---`.
2. Leave the lines above it as they are, and keep the file's name.
3. Save it as plain text, in the same place.

**On Windows,** edit the note on GitHub's website instead. Some Windows programs change the file in a way AI With Me can't read, and the note is skipped.

Your AI apps see the new words the next time they read your notes.

If the lines at the top get changed by mistake, AI With Me may skip that note, but it leaves the file where it is. Put the lines back as they were and the note returns.

To delete a note, delete its file. On GitHub, your repo's history still keeps the old copy.

## Using the files in another tool

The full format is public: [the AI With Me note file](https://github.com/sethshoultes/ai-with-me/blob/main/docs/note-format.md). It lists every line a note can have, its limits, and the rules for adding a note from another tool.
