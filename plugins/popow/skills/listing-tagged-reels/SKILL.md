---
name: listing-tagged-reels
description: "List Instagram Reels where others tagged a specific account. Include the posting account, link, date, views and any gaps in the period checked."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

`read_live_tagged_posts` reads the Reels that tag one Instagram account. Without it, say tagged posts cannot be read; a keyword search is not a substitute.

## 1. Settle the one account

Pass the handle or profile link the user gave, or the official handle a search result showed. If you have only a brand name, ask for its Instagram handle before making a billed call.

## 2. Read the period

- Pass the period the user asked for.
- For a sample, stop at the requested limit. To cover a period, follow `next_cursor` until null, up to 15 calls per request without asking between calls.
- Do not repeat a call to "check" a result; a repeat is billed and reads the same pages.

## 3. Report what was read

Give the number of videos and, for the ones the user asks about, the link, creator, publication date and views. In the same answer, say how many tagged posts were left out because they are not Reels. If the calls ended with `next_cursor` still set, say the period was not fully read, give the date reached, and offer to continue from there.

When supporting another task, return the matches and coverage gaps without a separate display. To show the requested Reels, follow displaying-selected-videos with their `video_id`.

## Anti-Patterns

- Reading tags for every brand a search mentions; read only the account the request is about.
