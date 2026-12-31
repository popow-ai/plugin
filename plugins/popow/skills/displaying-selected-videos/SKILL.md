---
name: displaying-selected-videos
description: "Display selected videos and ads as cards or sheets. Group them by creator for creator comparisons."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

## Display selected videos

Skip display for links-only replies or evidence going to another task. End a final recommendation or comparison of supported videos with one successful `show_media` call, from Popow and the web alike. Write every pick before that call; never send a draft, placeholder or partial set. Include every video named in the answer. If that call shows only some videos and its result has a `retry_hint`, follow the hint with one more call before you reply. If a call ends in an error, fix what the error names and call again. For both cards and sheets, mark only TikTok and Instagram picks from this conversation’s live search with `from_live_search: true`. Choose cards for recommendations, including creator shortlists. Use a sheet for comparisons or lists, and the brand layout for one brand’s UGC overview. Cards and sheets support up to 50 videos. If the picks do not all fit, say how many were left out. Use the returned data for titles, reasons and card groups. Display needs no video-analysis call. If the `preparation` receipt reports a failure, mention it. Do not poll for completion. Pass fields as its description says. For a search result sent by `video_id`, the server fills `live_cover_url` from that search, so leave it out. When you send a `url` instead (a video rejected as UNKNOWN_VIDEO), pass `live_cover_url` only if a tool returned one, exactly as returned; never replace it with a stored thumbnail. A current CDN cover is used directly; null or omission uses the signed resolver.

## Meta ads

A Meta video ad does not play in the card. To watch it, the user opens the original in the Meta Ad Library.

## By creator (cards)

Cards normally answer "which video": each card is a video and `group` sorts them. When the user wants to browse creators’ videos as cards, set `group_by: "creator"`. Each creator then gets a heading with their handle and follower count, and their videos run under it on one strip, so the user can scan an account's style and recent activity before moving to the next. Pass every video you have for that creator, with `creator.handle` on each and `creator.follower_count` when you read it. Posts read through checking-account-profiles-and-posts fit here: give each one the handle and follower count of the account it was read from, with its link, date and view count. The strip shows only the videos you pass; say in your reply whether they are the account's newest or just the ones a search found.

A user choosing creators wants to see each account's feed, and a strip holding only the one video that led you to a creator shows little of it. When that is all you have, show it and tell the user they can ask for those accounts' recent posts; checking-account-profiles-and-posts reads them for the accounts and the number the user chooses.

## Sheets

For `layout: "sheet"`, supply `sheet.columns` and `sheet.rows`. Align each row’s `cells` with the columns. A row may reference several videos in `video_ids`; every displayed video must appear in at least one row. Omit `sections`, `videos[].section` and `group_by`. If a requirement is unconfirmed, say what is unknown in the relevant row’s `cells`. Use `sheet.limitations` for a caveat that applies to the whole comparison.

A sheet scrolls sideways: the user sees the first two or three columns and reaches the rest only by scrolling. So before building one, work out from the request what the user is comparing or choosing between: videos, creators, topics, products or something else. One row stands for one of those, and its name is your first column.

- When a row is one video, the cover already leads the row; start with the title or what the video shows.
- When a row is something else, put its name first and set `sheet.columns_before_videos: 1`, so the name leads and the covers follow as that row's evidence. In a creator comparison sheet, use one row per creator, with the handle first and that creator’s videos in the row’s `video_ids`.

Order the other columns by how much each helps this user decide, the most helpful first. That depends on the request. For choosing a creator to promote a product it is usually why the creator fits and how the account performs, with one video's view count or date further right; for a user asking which videos are newest, the date belongs near the front. Judge it for each request: no column has a fixed place, and a column the user asked for by name keeps the place they gave it.

## Groups (cards)

Use `group` for the label in the user’s language. Omit it for a single search with no “Also worth a look” picks. For live recommendations, keep the selected grouping. For web-only results, use one label for web finds.

When web finds share a turn with live results, group every video by that same axis and mix both inside each group. Do not group or label by source or platform unless the user asks; each card shows its platform.

## Also worth a look (cards)

Use “Also worth a look” (`adjacent`) only for selected candidates with unconfirmed requirements. Skip this section when the user wants confirmed matches only.

Declare the section once in `sections` as `{ "id": "adjacent", "title": "Also worth a look", "note": "Partly matches the request; may widen the idea" }` ("그 외 고려해볼 만한 영상" and "요청과 일부만 맞지만 아이디어를 넓혀 줄 수 있어요" in Korean; translate both for other languages). Give each such video `section: "adjacent"` and a `group` naming what differs from the request (a different situation, product type, or UGC not confirmed), not a content format. Merge similar differences into 2–4 groups. Put a stray video in the closest group instead of making a separate group of one. Each `reason` says what it shares with the request and what is missing.

## Save draft

Leave out `save_context`: the card's save dialog starts its note from your `reason`, and the user edits it before saving.

## Failures

Keep each rejected video's original link in your reply with the returned reason. For incomplete searches, follow selecting-video-references “Where to search” when explaining gaps. Fill optional fields only with evidence and name sources accurately, including mixed sources. If the tool is unavailable, use the host's output.

## Anti-Patterns

- Counting a rejected video as a displayed card.
