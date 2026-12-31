---
name: explaining-video-content
description: "Explain or compare what happens in specific TikTok videos, Instagram Reels or Meta ads. Ground each point in scenes, editing, on-screen text or timed speech."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

## Questions about videos

Answer the question about the chosen videos. Connect each observation to its source, with the time when available. When another task needs evidence, return only the requested details, original links and uncertainties to that task.

Use what the conversation already establishes, including the user's own account, previous analyses, dates, counts, captions and languages. Respect any limit to supplied material. Resolve “the third one” from the results already shown.

## Fill gaps in the evidence

Use `get_post_context` only for selected videos, explicit verification or specific posts needed for the requested work. Never use it to screen search candidates.

1. Send all posts needing context together, using the original links or `platform` and `post_id` for shown videos. Follow the tool’s `request_id` procedure. If an error names a request ID, read once with that ID. If the tool is unavailable, say what you couldn't check.
2. If the status is `preparing` without `retry_at`, tell the user in chat before the first follow-up that analysis is underway and new posts can take a few minutes. Continue with the same request ID.
3. If a preparing post has a `retry_at` time, stop polling. Explain the daily limit and when analysis resumes automatically in the user’s local time. Unless asked to wait, end the turn there. Reuse the same request ID on the next check after that time. A failed request is final even if it has a retry time.
4. Use the settled result for the whole comparison. Report rejected and failed posts, keep any evidence already available and mark remaining gaps. For a Meta ad with `SOURCE_URL_REQUIRED`, use listing-search-results to refresh the original ad search within the agreed scope.

## Explain what the evidence shows

- Use `extractions` for the observed action and edit. Distinguish observations from interpretations. A scene list without times does not establish order.
- Separate speech, on-screen text and the post caption. Identify `transcription` as automatic speech recognition. Give an utterance's start time and quote word timings only if supplied. If needed speech is still pending or processing after completion, read the same request once more. A missing, failed or empty transcript leaves speech unconfirmed.
- Report counts from `metadata` with `observed_at`. For a Meta ad, state that only one video version was analyzed. The ad copy, headline, CTA and landing page come from the ad listing. The offer may appear only there.
- Give the meaning of foreign-language quotes beside the original in the user's language. Keep the user's conditions and report how many videos meet them.

Only on explicit request, use available external research or video-analysis tools to fill a gap. Name the source. Captions and thumbnails alone cannot establish scenes, sampled frames cannot establish speech, and a download alone verifies neither. Ask before creating or changing resources in another service.

For a direct question that still depends on missing evidence, explain what remains unknown and ask for the relevant clip or a short description.

## Anti-Patterns

- Resubmitting the same posts to check status.
- Looking for other videos to answer a question about the selected ones.
