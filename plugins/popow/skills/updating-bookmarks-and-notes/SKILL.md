---
name: updating-bookmarks-and-notes
description: "Save or remove video and creator bookmarks, or add, edit or delete their notes on explicit request. Report which changes succeeded."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

## Identify the change

Change only the signed-in person's requested bookmarks or notes. Use `whoami` only to resolve account uncertainty. Remembering something within this chat needs no write. Never store a conversation, passwords or access tokens.

Before writing, check the target and existing notes with `read_memory`. Use `get` for a known saved item ID, `search` for a video URL, post ID or distinctive note, or `list` with the exact creator account. Check the returned identity. If the lookup fails or the target is ambiguous, stop and explain what is missing. Keep this lookup internal.

Use the matching `kind` and a new UUID `operation_id` for each distinct change. Only `save` accepts `confirmation`.

## Save a bookmark or add a note

- For a TikTok, Instagram Reel, YouTube Short or Meta ad, keep the original URL. Include the verified title, caption as `description`, and creator handle when known.
- For a creator, copy the platform and numeric account ID from the verified Popow profile (`read.account.platform_account_id`) or video (`creator.platform_account_id`) for that account. Include the returned handle, display name and TikTok `sec_uid` when present. If the ID is missing, explain that a handle can change and saving the right account requires its numeric ID. Ask for its Popow profile or video result. Never guess the ID. Check `list` with `kind: creator` and `creator: {platform, platform_account_id}`. Save only the account and note.
- Reuse an identical note. A new reason for the same item appends a note. For a correction, update the existing note.
- Preserve the user's note or reason as supplied (`given_in_request`). If they explicitly choose no note, use `without_note`. A bare “save this” gives permission but contains no note.
- If the note choice is open, end the turn with one short question. Offer to keep a plain-text draft (`kept_draft`), edit it (`edited_draft`) or save without a note. Use the known reason, what caught their attention, the product or brand and words they will search later. For a creator, include the account's fit and the relevant video titles and links. With only a URL, ask for a reason or keywords instead of fetching the video. Explain that it may be hard to find again without them. Do not ask twice.
- Once the choice is clear, call `write_memory` with `action: save`, the correct `kind`, `confirmation` and verified data. If there is no note or descriptive text, explain how to find it by link or by browsing.

## Correct or remove

- Edit with `update`, the saved item `id`, and `data: {note_id, note}`. Preserve the rest. To clear the text while keeping the bookmark use `note: null`.
- To remove one note, use `remove` with `id` and a top-level `note_id`. If this is the last note and the bookmark should remain, use `update` with `note: null` instead. Removing the last note also removes the bookmark. Omit `note_id` only to remove the whole bookmark and all its notes.

Report what changed, what was already present and any failures. For an unknown write result inspect the item or retry identical input with the same `operation_id`. Never claim success without confirmation.

## Anti-Patterns

- Editing a note by saving a copy and deleting the original.
- Repeating a write after a definite failure or treating a failed lookup as an empty list.
