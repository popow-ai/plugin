---
name: reading-tagged-posts
description: "Use when the user wants the Instagram Reels in which other accounts tag one account, usually a brand's official account: who tagged it, when, and with what views, read live. Keyword search for videos uses searching-live-videos; one account's own posts use looking-up-creators."
metadata:
  harness-level: L2
  layer: entity
---

`read_live_tagged_posts` reads the Reels that tag one Instagram account. Without it, say tagged posts cannot be read; a keyword search is not a substitute.

## 1. Settle the one account

Pass the handle or profile link the user gave, or the official handle a search result showed. If only a brand name is known and no account was identified, ask which account instead of guessing a handle: a wrong handle is billed and reads another account's tags.

## 2. Read the period

- Pass the period the user asked for.
- While `next_cursor` is not null, continue with it, up to 15 calls in one request, without asking between calls.
- Do not repeat a call to "check" a result; a repeat is billed and reads the same pages.

## 3. Report what was read

Give the number of videos and, for the ones the user asks about, the link, creator, publication date and views. In the same answer, say how many tagged posts were left out because they are not Reels. If the calls ended with `next_cursor` still set, say the period was not fully read, give the date reached, and offer to continue from there.

To show the videos, follow showing-videos with their `video_id`.

## Anti-Patterns

- Reading tags for every brand a search mentions; read only the account the request is about.
