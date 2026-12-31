---
title: Legacy: what you keep and who may ask
summary: Choose which of your notes the people you trust can ask about after you die, name them and a trustee, and read what you kept. Nothing is shared until asking opens.
page_level: public
topics: [memory, legacy, privacy]
sources:
  - sethshoultes/ai-with-me-dev#431
  - sethshoultes/ai-with-me-dev:docs/superpowers/plans/2026-12-18-legacy-slice3.md
  - sethshoultes/ai-with-me-cloud:src/legacy.ts
  - sethshoultes/ai-with-me-cloud:src/legacy-tab.ts
  - sethshoultes/ai-with-me-cloud:src/legacy-people.ts
  - sethshoultes/ai-with-me-cloud:src/legacy-review.ts
  - sethshoultes/ai-with-me-cloud:src/legacy-trustee.ts
  - sethshoultes/ai-with-me-cloud:src/legacy-cancel.ts
  - sethshoultes/ai-with-me-cloud:src/legacy-ask.ts
  - sethshoultes/ai-with-me-cloud:tools/legacy.tools.json
  - sethshoultes/ai-with-me-cloud:src/pages.ts
  - sethshoultes/ai-with-me-cloud:src/mail.ts
reviewed: 2026-12-18
status: current
---

# Legacy: what you keep and who may ask

Some of what you've written down, you may want the people you love to be able to ask about after you're gone. Legacy is where you choose which notes to keep for that, and who may ask. Until asking opens, nothing is shared with anyone.

## What you keep

Turn Legacy on in the **Legacy** box on the **Memory** tab of your account at [mcp.ai-with-me.com/account](https://mcp.ai-with-me.com/account). Then tick the Public notes you want kept, or mark a whole topic. A marked topic also covers the notes you save there later.

- **Only your own Public notes.** Private notes, forwarded emails, imports, web clips and form entries are never used for Legacy. See [Note levels](note-levels.md).
- **Your rulings too,** if you have any from Decisions. Asking can answer from them, and the review lists them.
- **Your marks are stored on ai-with-me.com,** not in your note files. Your notes themselves never move.
- **Turning Legacy off keeps your marks,** so you can turn it on again later. Remove all your marks with **Remove all**, which asks first.
- **Some notes are left out.** Legacy looks for words about money, passwords, logins and legal matters, for text that looks like a key, and for hidden text. When it finds one, it doesn't use that note. The review marks each one with "Won't be used" and the reason, so you can reword it.
- **It doesn't catch every such note.** So read each one to the end. If you wouldn't want a note quoted, find it under **Your notes** on the **Memory** tab, untick **Keep this note** and press **Save Legacy marks**. If a topic keeps it, unmark the topic.

## Who may ask

Under **Who may ask**, add the email address of each person who may ask about your kept notes, up to 10 people.

- **They need nothing yet.** Naming someone sends them nothing. **Tell them now** sends that person one email from us, with your address, saying you've named them. It never includes your notes.
- **Choose when asking opens:** "After I've died" (your trustee tells us, then we wait 30 days), or "Now, while I'm alive". Now emails each person you named that they can ask. Turning Legacy off puts it back to "after I've died".
- **Your notes go to an outside model when someone asks.** When someone asks, your kept notes and their question go to an outside AI model, Ollama Cloud, to find the answer. Only your own words come back.

## Your trustee

Name one trustee as well. Without one, no one can tell us you've died, so your notes stay closed. Your trustee has to be told before they can report: press **Tell them now** beside their name.

Your trustee signs in with their own address and finds your Legacy on their **Account** tab. They can:

- tell us you've died;
- end your Legacy, or remove someone you named;
- unmark a note by its id, if you gave them one, and unmark topics once asking opens;
- step down.

They can't read your notes or add anyone. Every change they make emails you. A trustee can only ask if you name them as someone who may ask too.

## Read what you've kept

Nothing you've kept can be asked about until you've read it. Under **Before anyone can ask**, press **Read what you've kept**. The page shows the whole of each kept note, then of each ruling. Someone who asks may be shown any part of them. A note that may name someone says so. Press **I've read these** at the end.

- **A mark made after you read waits.** The box says how many kept notes are waiting for you to read them, and those notes can't be asked about until you read again.
- **A note you change later waits too.** If a note you've read is edited, it has to be read again before anyone can ask about it.
- **If your list changes while you read,** say an app saves a new note into a marked topic, the button refuses: "Your list changed while you read it." Read it again, then press it once more.
- **Once a year we email you** to check that Legacy is still set the way you want. If you don't confirm, nothing is deleted.

## If your trustee reports your death

1. Your trustee tells us you've died. We email you straight away, in case it's a mistake, with a link to cancel the report. Every page of your account shows a banner with **Cancel it, I'm here**.
2. We remind you 7, 21 and 28 days after the report.
3. 30 days after the report, asking opens, and we email each person you named.

**Any sign-in cancels it.** Signing in to your account cancels the report, and so do the link in each email and the banner's button. This works even after asking has opened: it closes asking again. After a cancel, your trustee can't report again for 30 days. Your trustee can also withdraw their own report.

An AI app you use calling AI With Me doesn't cancel a report, because scheduled tasks and automations keep calling after a death. While a report stands, your own AI app's answers say where to cancel it.

## Asking

Once asking is open, each person you named can ask about the notes you kept, one question at a time, through their own AI app at `https://mcp.ai-with-me.com/legacy`. They get your own words, quoted and dated, or a plain answer that you didn't write about it. Only when someone asks, your kept notes and their question go to an outside service, Ollama Cloud, to find the answer. What they see is only your own words, quoted and dated. How it works for them is on [Asking about someone's Legacy](legacy-asking.md).

## Good to know

- **Turning Legacy off closes asking** straight away, and clears a report. Nothing you kept is deleted.
- **The people you named are matched by address** when they act. If they delete their account and sign up again with the same address, they're still the person you named.
