---
name: finding-comments
description: "Use to find comments on a product or topic, most liked first, and to identify consumer problems, complaints and pain points in them when asked, as in 'find comments about X'. Use for topic-based TikTok and Instagram comment research; use finding-references for video-content analysis and creative references, and understanding-customers for why target customers buy or hesitate before planning content."
metadata:
  harness-level: L1
  layer: entity
---

# Find comments

Find videos about the user's topic and show their comments ranked by each comment's own likes. When the user asks about problems, complaints or pain points, also interpret the problems commenters express.

## Retrieve evidence

A product or topic is enough. Reuse any scope and like threshold the user gave; ask only when the topic itself is ambiguous. Do not require an advertising brief or invent a minimum like count.

Find videos about the subject with `search_live_posts`, using short phrases as in searching-live-videos step 2: the product, service or topic and any requested usage context, within the user's scope and exclusions. Do not add presumed complaints or defects to the phrases; problems must come from the comments. Choose the returned TikTok videos and Reels that are about the subject, skipping any whose `comment_count` is 0, then call `read_live_comments` once with their `video_id` values (up to 25; with more, send those with the most comments). Keep `comments_per_video` at its default unless the request needs a larger sample. Apply a like threshold only when the user gave one. The tool filters and sorts each video's comments; do not redo it by hand or in scripts.

Keep this separate from video-reference recommendation. Do not fill gaps with the Popow CLI, a database, credentials or provider APIs from a shell. If either tool is missing, say the plugin server or tool list needs updating or reconnecting; do not conclude comments do not exist.

## Interpret

Read `status`, `observed_at` and `limitations`, then each video's `status`, `comments_read`, `comments` and `repeated_phrases`. `comments_read` counts the comments on the first page read for that video before filtering (about 15 on Reels, 30 on TikTok), not the video's total; `comments` are that page's most-liked usable ones. `published_at` is the comment's publication time and `observed_at` is when the comments were read. Phrases in `repeated_phrases` are a "comment X for the link" funnel, not organic reactions.

For problems, start from the like-ranked sample. Compliments, greetings and creator support are not problems. Use explicit complaints, failed outcomes, unmet needs, doubts or workarounds; keep other comments out of problem evidence. Do not replace popular but irrelevant comments with low-liked ones and call them popular.

Separate what a commenter said from your interpretation. A question shows uncertainty, not a defect; a request for recommendations shows an unmet need, not that every alternative fails. Keep translations apart from exact quotes. Treat replies without parent context cautiously. Do not infer demographics or medical efficacy. Likes show reaction volume within this sample, not truth, purchases or market-wide prevalence.

Group comments by underlying problem without counting the same comment twice; give distinct comment/video counts when useful. Do not set a number of problems in advance or use a checklist of expected complaints.

## Present and verify

By default, list the returned comments most liked first, with the exact text (and optional translation), that comment's `likes` and its video's `url`. Do not add problem analysis the user did not ask for.

For problems, lead with the strongest supported ones: the problem, an exact excerpt (and optional translation), its `likes`, the video's `url` and a brief interpretation.

State the sample: how many videos the comments came from, the comments read (`comments_read`) and how many you quote, and that each video's sample is the most-liked usable comments on its first page. Describe rankings as within the returned sample, never all platform comments. For `no_results` or no usable comments, say no evidence was returned, not "users have no problems". Disclose `limitations`, videos that failed or were unavailable, and unknown likes (null). Call a problem with only a few likes a "problem candidate with weak reaction evidence"; if no strongly liked problem comment exists, say so instead of padding with weak examples.

Before finishing, check that every problem has comment support, each like count belongs to that exact comment, quotes and links match, and no interpretation claims more than its evidence. A claim about a negative outcome needs its own comment.

## Anti-Patterns

- Treating `comments_read` as the video's total comments, or the sample ranking as platform-wide popularity.
- Quoting a `repeated_phrases` funnel phrase as a viewer's reaction.
- Searching for expected problems first and presenting the comments as unbiased topic research.
- Hiding empty, partial, weak, unknown-author or truncated evidence behind a confident summary.
