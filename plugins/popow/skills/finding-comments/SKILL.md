---
name: finding-comments
description: "List TikTok or Instagram comments ranked by likes with original wording, source links and sample size. Flag complaints on request."
metadata:
  harness-level: L1
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

# Find comments

Show comments from the requested sample ranked by each comment's own likes. When the user asks about problems, complaints or pain points, also interpret the problems commenters express.

## Retrieve evidence

Reuse supplied comments. For fixed posts, read only missing comments with `read_live_comments` using their verified `video_id` values from search results. Skip posts with zero comments. Report any post you cannot identify or read without substituting others. Keep supplied and retrieved samples separate.

Search only if the user wants you to choose posts. A product or topic is enough. Reuse any scope and like threshold the user gave. Ask only if the topic itself is ambiguous.

When choosing posts, include `engagement` in `fields` on every `search_live_posts` call for comment counts. Find posts about the subject using short phrases as in listing-search-results: the product, service or topic and any requested usage context, within the user's scope and exclusions. Do not add presumed complaints or defects to the phrases; problems must come from the comments. Choose the returned TikTok videos, Instagram Reels and Instagram carousels that are about the subject, skipping any whose `comment_count` is 0, then call `read_live_comments` once with their `video_id` values (up to 25; with more, send those with the most comments). Apply a like threshold only when the user gave one. The tool filters and sorts each post's comments; do not redo it by hand or in scripts.

When the user wants more of one post's comments, or how many on it say something (such as doubt its price), confirm its cost with the user and call `read_live_comments` with that one `video_id` and `more_comments: true`, as the tool describes, then find those comments by reading what comes back. It reads a new sample: never add its counts to earlier results or a stored analysis, whose comments may overlap.

Keep this separate from video-reference recommendation. Do not fill gaps with the Popow CLI, a database, credentials or provider APIs from a shell. If a required tool is missing, say the plugin server or tool list needs updating or reconnecting; do not conclude comments do not exist.

## Interpret

Read `status`, `observed_at` and `limitations`, then each post's `status`, `comments_read`, `comments` and `repeated_phrases`. `comments_read` counts the comments on the first page read for that post before filtering (about 15 on Instagram, 30 on TikTok), not the post's total; `comments` are that page's usable comments, most liked first. `published_at` is the comment's publication time and `observed_at` is when the comments were read. Phrases in `repeated_phrases` are a "comment X for the link" funnel, not organic reactions; after `more_comments`, each groups comments that read the same, read as the tool describes.

For problems, start from the like-ranked sample. Compliments, greetings and creator support are not problems. Use explicit complaints, failed outcomes, unmet needs, doubts or workarounds; keep other comments out of problem evidence. Do not replace popular but irrelevant comments with low-liked ones and call them popular.

Separate what a commenter said from your interpretation. A question shows uncertainty, not a defect; a request for recommendations shows an unmet need, not that every alternative fails. Never put a translation inside the quotation marks of an exact quote. Treat replies without parent context cautiously. Do not infer demographics or medical efficacy. Likes show reaction volume within this sample, not truth, purchases or market-wide prevalence.

Keep the ranked list for a request to flag complaints. For a report by theme, pass the sample and its limitations back to the analysis workflow before grouping or counting. Do not impose a target number of problems or a checklist of expected complaints.

## Present and verify

By default, show the returned comments that speak to the user's request (all of them when the user asks for the full list), most liked first (a `more_comments` read: in the order returned), with the exact text (plus its meaning in the user's language beside it when the comment is in a language the user does not write in), that comment's `likes` and its post's `url`. Do not add problem analysis the user did not ask for.

For problems, lead with the strongest supported ones: the problem, an exact excerpt (plus its meaning in the user's language beside it when the comment is in a language the user does not write in), its `likes`, the post's `url` and a brief interpretation.

State the sample: how many posts the comments came from, the comments read (`comments_read`) and how many you quote, and that each post's sample is the usable comments on its first page. For a `more_comments` read, state instead what its `sample` reports, and count what the user asked about as N of `sample.comments_returned`, quoting every comment you count. Describe rankings as within the returned sample, never all platform comments. For `no_results` or no usable comments, say no evidence was returned, not "users have no problems". Disclose `limitations`, posts that failed or were unavailable, and unknown likes (null). Call a problem with only a few likes a "problem candidate with weak reaction evidence"; if no strongly liked problem comment exists, say so instead of padding with weak examples.

Before finishing, check that every problem has comment support, each like count belongs to that exact comment, quotes and links match, and no interpretation claims more than its evidence. A claim about a negative outcome needs its own comment.

## Anti-Patterns

- Treating `comments_read` as the post's total comments, or the sample ranking as platform-wide popularity.
- Quoting a `repeated_phrases` funnel phrase as a viewer's reaction.
- Searching for expected problems first and presenting the comments as unbiased topic research.
- Hiding empty, partial, weak, unknown-author or truncated evidence behind a confident summary.
