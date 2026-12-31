---
name: listing-search-results
description: "List the requested page of social video or ad results in search order. Report coverage gaps and whether another page is available."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

## Read the requested page

Keep the query and filters. For a next page, pass the previous `next_cursor` as `cursor`. If it was null, report that there is no next page and stop. When that cursor is unavailable, ask for the previous search rather than silently starting over.

On every TikTok or Instagram search, even broad searches and retries, choose `fields` for all active requirements and later steps. Send `fields: []` when defaults suffice. Use `speech` for spoken words or language, `music` for tracks, `engagement` for comments or interaction counts, `dates` to report publication dates, `discovery` for hashtags or matching phrases, `account` for profile details or coauthors, and `promotion` for ad or partnership checks. Missing evidence is unknown.

When all the Instagram search terms are `@handles`, choose by what the user wants to find. For an account’s own posts, follow checking-account-profiles-and-posts. For Reels where others tagged the account on Instagram, follow listing-tagged-reels. For related videos using the handle as a keyword, use `search_live_posts`.

Use short phrases people in the intended audience use for the situation or action. For Spanish speakers in the US, try “rutina antes de dormir” for a bedtime routine. For social videos, include a product name only when the search is about that product.

- **Social videos**: search once, covering every angle in that single call: each extra call costs a full judging round. Omit `platforms` unless the user restricts the platforms. Use `conditions` only for mandatory date, view count and duration limits. Judge language and location from the results.
- **Meta ads**: pass `platforms: ["meta"]`. For Meta ads alone, skip social search. For both, search each source separately. Search ads by what is advertised, the product or category in two or three words (“protein shake”, “app para estudiar”), not by the situation phrases used for social videos. Map the requested country to `country` (US for the example above). Leave it unset for language alone. Match `active_status` and `media_type` to the request. The defaults cover active video ads. Flag any requirement you cannot verify.
- **One advertiser’s ads**: pass the page ID or Ad Library advertiser link as `advertiser`. For a brand name alone, use `search_live_advertisers` first. Choose the page as that tool describes and name the page you used. Add a phrase only to narrow that advertiser’s ads.

## Report coverage

If the search service is unavailable, stop without retrying and report what you could not verify.

Check the overall status and `limitations` alongside each platform and phrase in `queries`. Advertiser-only searches can omit query rows. Keep usable results from partial searches. If a search failed or ads were skipped, report the gap in what you could verify. Even a phrase marked `no_results` can have unreadable ads. For a genuine empty Meta search, state the filters that returned no matches and wait for the user to change them.

A page holds up to 80 results and may be cut earlier. Return the results in search order with the original links, any gaps and whether another page is available. When supplying evidence, pass the fields and cursor to the requesting task without a separate display. For a standalone page, use displaying-selected-videos within its display limits. State how many results were omitted.

## Anti-Patterns

- Filtering or reranking a requested page by relevance or views.
- Reading more pages without a request from the user or the task that needs the results.
