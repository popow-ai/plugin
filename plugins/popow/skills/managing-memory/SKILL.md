---
name: managing-memory
description: "Use when the user asks to save or revisit videos or creators with notes, browse saved items, edit/delete saved items and notes, or find a video they generated earlier by why or how it was made. Also use when reference work depends on previously saved videos or creators. New searches use finding-references; video display uses showing-videos."
metadata:
  harness-level: L2
  layer: entity
---

## Personal saved list

Saved items belong to the signed-in individual. Use whoami only when account identity needs resolving. Do not ask for an organization or collection. Without the memory tools, say personal saved-list memory is not connected and never claim a save.

## Recall and browse

- Search saved videos and creators with `read_memory` `search` (keyword match across titles, descriptions, handles, names and memos) when the user asks to find something they saved; do not call it on every message. The user's current instructions win.
- For a complete list, request up to 20 items per page with `list` (`kind: post` or `kind: creator`). Follow `next_cursor` until there are no more pages.
- Show saved videos through showing-videos with `saved_note` (every note as stored, newest first) and a short format `group` in the user's language, the same name for every video of that format. Do not search live just to show saved videos.
- When the user wants saved references for new work, first show the matching items with their notes and ask which to build on when several fit. For a brand, product or hook, search the notes and say keyword search may miss items; use `list` for a complete set.
- Saved creators (`kind: creator`): `search` finds them by handle, name or note; `list` with `creator: {platform, platform_account_id}` is the only exact match for one account. Give the creator's notes in your reply; a saved creator has no card and no saved videos.
- Videos the user generated with Popow are not saved items. Find one with `query_generation` `history` and `query` (words from its purpose, reference or decision), tell it apart by its `memo`, and play the chosen one with `show_web_videos` `layout: generated_video`. A `video_id` in the memo is `{platform}_{post id}`: read a TikTok, Instagram or Meta reference again with `get_post_context`, or show any of them from its original link (TikTok `https://www.tiktok.com/@/video/{id}`, Instagram `https://www.instagram.com/reel/{id}/`, YouTube Shorts `https://www.youtube.com/shorts/{id}`, Meta `https://www.facebook.com/ads/library/?id={id}`). Do not make up context for a video without a memo.
- Report partial results, missing items and failures. Do not invent reasons for saving.

## Save

- Save a video (`kind: post`) only on an explicit request, with its original link (TikTok video, YouTube Shorts, Instagram Reel or Meta Ad Library ad) and verified fields.
- A bare "save this" / "저장해줘" is permission, not the note. Unless the user's message already holds the note (their reason, taste, hook points or keywords), reply with a drafted note and ask once, briefly: save with this note, change it, or save without a note. Call `write_memory` only after they answer. End the reply with that question; do not explain why you ask or that nothing is saved yet.
- The note replaces the reference sheet users keep by hand and records why/what taste led to saving it, found later by keyword search. The user sees it word for word as their memo, so write plain sentences with no headings, format-name line or numbering: why the video is worth keeping (what holds viewers, the taste/preference or reaction it triggers such as curiosity or relatability; not a scene summary), plus what else the user keeps: their reason, product, brand and how it appears, similar links or remarks. Draft it from returned metadata (opening, key point, central appeal, comment reactions), the caption and the current task.
- Pass the video's verified title, `description` (its caption) and creator handle when known; they keep a note-less save findable. When none is known (only a link), do not collect or analyze the video to draft a note: in the same question ask for their reason and a few words to find it by, and say that without them it will be hard to find. If the user declines or gives nothing, save without a note and do not ask again; when no note or verified text exists, say it can be found only by browsing the full list.
- Read existing items first to avoid saving an identical note twice. Saving the same video or creator again keeps one deduplicated item and appends the new memo to its memo log.
- Save a creator (`kind: creator`) only on an explicit request, from a Popow video result of that account. Copy `platform` from the video's `platform` and `platform_account_id` from its `creator.platform_account_id`, exactly as returned. If the result has no `platform_account_id`, do not retry with a handle: say that account's id is missing and offer to save from one of that account's video results. Add the handle, display name and `sec_uid` (TikTok, when the result has one) as returned. A creator save holds the account and the note only: do not pass videos.
- A creator save asks the same note question as a video. The note is all that is kept about why, so draft it in detail: the product or brand fit, how their videos work, and which videos led to the choice (each one's title or what it shows, and its link).
- For a creator, read existing notes with `read_memory` `list` and the `creator` filter. Follow the user's intent: update an existing note for a correction, reuse it for the same context, or append a new memo for a new context. Ask only when that intent is unclear.
- Store only the requested saved items and notes, never an entire conversation, passwords or access tokens.

## Correct and remove

- Resolve the item with `list`/`search`/`get` and update or remove by the returned ID.
- To correct a note, update by `id` and `note_id`, keeping what the user did not change; `null` clears the note text. Never save a copy and delete the original to edit a note.
- Remove only a resolved target the user asked to delete. Pass `note_id` to delete just one memo (if it was the last memo on that item, the item is deleted too); omit `note_id` to unsave the video or creator and delete all of its memos.
- For an unknown write result, inspect the item or retry identical input with the same `operation_id`. Never present a fresh save as a safe retry.

## Anti-Patterns

- Automatically saving search results without an explicit request.
- Replacing saved-item browsing with new search results, or silently weakening a failed recall.
- Saving a creator by handle or name, with an id from another account or a made-up id.
