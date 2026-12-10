---
name: finding-references
description: "Use for every video reference request, whatever platform it names: search live social videos with searching-live-videos, clarify requirements, write the checklist and conditions, judge results, follow-up and more-like-this searches, too few matches, a developed brief. For topic comments and comment-based consumer problems use finding-comments."
metadata:
  harness-level: L2
  layer: entity
---

## Where to search

Search live social videos with `search_live_posts`, following searching-live-videos. If the user limits the platform ("Reels only", "TikTok only"), pass that platform as `platforms`. Naming a platform without "only" does not narrow the search: "find Reels" still searches every platform.

- Without `search_live_posts`, or for a platform it does not cover, follow researching-on-the-web.
- Settle the questions below, write the checklist (searching-live-videos step 1), then search.
- A follow-up searches the same platforms as the search it continues unless the user changes them. Put every already shown post ID in `exclude_post_ids`.
- Keep live-search failures and diagnostics internal; do not mention them to the user. If a platform failed or returned nothing for every phrase, do not search it live again in the turn. Present the successful results within the user's requested scope. Report only unmet result requirements, not the internal cause.

## Before searching

Read the request and the relevant conversation. Identify what the user wants to learn or make, which requirements are mandatory, which are preferences, and which Popow can verify. Reuse decisions already made.

Before the first search in a conversation, check saved preferences once with read_memory search on the request; apply them as preferences, never as mandatory filters, and let the current request win. Never ask the user to set up memory. When the request depends on saved products or previous saves, follow managing-memory. A request to show saved videos is memory browsing, not a new search.

Clarify any conflicting requirements first. Search right away only when the request or conversation already sets a direction: the user asks to see a range ("all kinds", "a variety", "broadly"), describes the scene, format or purpose of the videos they want, or agreed on a direction earlier. State the scope in one sentence, then search. A topic or product alone sets no direction, even with "find references" or with only platform, date or view limits: ask in one message whether to search broadly now or narrow it down together, and end the turn without searching. Apply those limits once the direction is set. When they choose to narrow it down, ask one focused question per turn and search once the direction is set.

For everyday judgments such as "good references" or "good reactions", use fit to the user's purpose and recorded engagement. Explain your choice without asking for a scoring system or inventing a numeric filter.

Use the available fields to resolve required conditions. If a detail remains unknown, distinguish candidates from confirmed matches and continue the useful parts of the search. Ask before changing a requirement, not merely because one field is missing. Viewer reactions need comments, not video content.

## Write the search

- **Checklist**: what helps the user's stated purpose. Separate what they are making from what they want to learn from other videos. Use their product and situation as context; require them in matches only when the request asks for that match. Keep the user's explicit requirements and relationships; never generalize them away to get more results. Keep production method or creator type when the user explicitly requires it, using available labels and disclosures to assess it. Before searching, check the checklist for assumptions the user did not state and fix them, even after announcing it.
- **Phrases**: the short platform searches of searching-live-videos step 2, covering the content and structure to find. Keep the product name out unless the topic is that product.
- **conditions**: only the mandatory publish-date, view-count and length limits the user asked for. Judge every other requirement on the checklist from each result's returned fields. Never turn preferences into filters or change requirements without the user's agreement.

## Explain the results

- Judge with the user's requirements, not details you added. A requested count does not relax those requirements: keep useful alternatives separate from matches and outside the qualifying count. For creative references, separate close matches to the whole execution from variants with one transferable element; say what transfers and what differs.
- A platform AI label or creator disclosure can establish AI-made visuals with attribution. Video analysis describes scenes, not the production method. AI editing alone does not establish generated visuals. A brand-provided trial link can establish collaboration without cash payment.
- For a campaign, check `published_at` for timeliness. `snapshot_at` is only when counts were checked; do not infer when views happened.
- Lead with the requested answer: what fits, why, and what to borrow. Mention only gaps that affect that choice. Do not replace requested references with offers to write copy or plans.
- Collect a candidate only to resolve a gap that would change the recommendation or establish a required condition. Never bulk-collect to fill fields.
- Popow returns videos, not accounts: group by `creator`; who runs an account needs a web check or stays unverified.

## Too few matches

Never change a mandatory requirement, filter, problem or topic without the user's agreement. When fewer videos pass than you will show (and the filters did not just change), search once more in the same turn as searching-live-videos step 4 says, in plainer terms without details you added, excluding post ids you have, and show both results. Still short: consider comparable products for the same buyer within the agreed scope and label the widening. If the picks are still short, fill the rest with web search in the same turn (researching-on-the-web) without asking. Report the shortfall only when web search is unavailable or still short.

## Follow up

Answer questions about dates, counts and languages from the results you have. For a question about what shown videos say or show that those results do not settle, follow starting-from-a-video instead of searching again. For a new search, copy your previous arguments and change only what the user changed. If a filter-only change returns nothing, report it; do not rewrite the phrases. For more like a pick, if the one they name was not shown but only one shown pick could be meant, say so and use it. Search with phrases for what the pick shows (its topic, product, format or structure, from its returned fields or `get_post_context` when those do not settle it), keep the checklist, and put the pick and every shown post ID in `exclude_post_ids`. A trait the returned fields cannot show, such as a hook's exact sequence, stays unconfirmed until checked as below. For "popular" without a number, do not ask: state the recent range you use and order picks by recorded views.

For questions about a chosen video's opening, scenes, speech or editing, follow starting-from-a-video. Match the meaning of the request. A clear paraphrase can qualify without repeating the user's exact keyword.

## Carry a developed brief into the search

When the user developed a concept from comments, research or discussion, carry that idea forward instead of restarting from the product category.

- Keep the source observation separate from your interpretation. If selection depends on highly liked comments, check that comment's own reaction count and source; post reactions, repeated mentions and views do not show comment popularity. Do not present a derived concept as an actual comment or its popularity as proof an ad will work.
- Keep on the checklist the purpose, required hook or conflict, narrative relationships and any need for one complete video. Keep the human conflict and why the audience relates; generalize incidental settings, and do not require the source comment's exact scene or wording unless asked.
- For an ad reference built on a relatable hook, describe what the opening must show, how that situation creates a product need, and how product use follows. A quick demo alone does not meet a required hook. If the user wants one complete reference, do not substitute several partial videos.
- Search with phrases for the situation and content to match, not a transcript or reaction thresholds; judge each result against the checklist.

Check required elements against each video's own evidence. For a required opening hook, identify the opening scene, line or on-screen text and its link to the product use that follows; a title, rank, category or benefit caption does not establish it. Verify an unsupported required hook or sequence through an available host analysis route before counting it. If no result verifies a requirement, say which one, and retry within the limit above without weakening the brief.

## Anti-Patterns

- Imposing a fixed shortlist size when the user gave none, or adding weak live picks to fill a number.
- Labeling unreviewed candidates unsuitable.
