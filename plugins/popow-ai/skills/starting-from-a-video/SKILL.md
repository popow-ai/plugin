---
name: starting-from-a-video
description: "Use to understand a TikTok or Instagram Reels link or answer follow-up questions about a selected video's scenes, opening, speech or editing. For similar-video searches, use finding-references."
metadata:
  harness-level: L2
  layer: entity
---

## Searching from a reference video

Use analysis only to understand a user-provided or selected reference, verify specific posts on request, or create a deliverable the user requested from those posts, such as a brief. For a bare reference link, first get enough information to understand the video. Ask about the production purpose only if it would change the search target or selection criteria; a broad exploration request needs no purpose.

Answer from the evidence already returned before requesting more. Distinguish speech from on-screen text and use the supplied timing. If the transcript timestamps an utterance at 0:07, cite that as its start time. Give individual word times only when the source provides them.

First check which tools this connection exposes. If `get_post_context` is unavailable, say that Popow cannot prepare the link here. Use external sources only on request. Continue with the search only when the reference has enough evidence.

When `get_post_context` is available:

1. Call `get_post_context` with the link and follow its `request_id` procedure. If a call errors but names a `request_id`, read once with it.
2. Use the returned `extractions`, `metadata` and `transcription`. For missing evidence, use the routes below.
3. If the user also asks for similar videos, write the checklist and short search phrases from the reference's `extractions` and `metadata` (or another route below), following finding-references. Match the aspects the user requested, such as topic, product category or structure. For structural references, generalize only details the user has not required. Search with the user's own product or topic when known. Pass the reference's post id (numeric TikTok id or Reels shortcode) in `exclude_post_ids`. Retain the agreed `conditions`, search with `search_live_posts` and explain each result by how it resembles the reference; a resemblance the returned fields cannot show stays unconfirmed.

## Questions about videos

This covers given links and videos you already showed ("the third one", "these"); the user does not need to give links again. Answer from what you already have when it settles the question, such as counts, dates, captions and languages.

Otherwise call `get_post_context` with every post the question is about in one call (their `platform` and `post_id`, or the links), Meta ads included, and follow its `request_id` procedure. Its context comes back only once every post is settled, so answer the whole question, a comparison included, from that one result. Use `metadata`, `extractions` and `transcription`:

- What is said: use `transcription` utterances and words with their times. It is machine speech recognition, not on-screen text or a verified quote. If a transcript you need is `pending` or `processing`, read once more with `request_id`; if it is still not ready, say the speech is not confirmed yet. A null, `failed` or utterance-less transcript is unconfirmed, never proof that nothing is said.
- Counts: use `metadata` with its `observed_at`.
- Meta ads: their context is the video analysis and the transcript of that video, for one version of the ad; say other versions are not covered. Their body text, headline, CTA and landing page come from the search result (`metadata.caption` is null), and a silent ad's offer and CTA may be only there.

When that context does not settle a point, say Popow's analysis does not show it instead of guessing.

While `status` is `preparing` and a post carries `retry_at`, Popow's daily video analysis limit is reached and nothing changes before that time: stop reading, tell the user the analysis resumes on its own after `retry_at` in their local time (a start time, not a finish time), and read the same `request_id` after it. A failed request is final even when a post carries `retry_at`.

In every answer:

- Keep the conditions the user set. When fewer videos meet them than asked, say how many do instead of adding videos that do not.
- Report every rejected or failed post and what stays unconfirmed.


## Reference analysis outside Popow collection

Only if the user requests external research, try the host's browser, download and video-analysis tools, and web-search the post id and handle (caption-level evidence). Captions or thumbnails are not a watched video, sampled frames are not a full transcription, and downloading alone is not analysis. Do not create or change resources in another service without the user's agreement. Name the actual source and keep unsupported features unconfirmed.

If the available evidence is insufficient, state the blocker and in the same message ask for the file or a short description, and what they are making or the problem it solves. If they cannot describe the reference, do not ask again: search from their product's concrete situations (the problem, the scene of use), not moods, and say similarity to the reference is unconfirmed.

## Anti-Patterns

- Resubmitting posts or the question instead of reading the existing `request_id`.
- Searching again to answer a question about videos already shown.
