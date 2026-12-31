---
name: selecting-video-references
description: "Select social videos or ads that meet the user’s criteria or resemble a chosen example. Provide links, explain the fit and flag unverified details, respecting requests for links alone."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

## Before searching

Read the request and the relevant conversation. Identify what the user wants to learn or make, which requirements are mandatory, which are preferences, and which Popow can verify. Reuse decisions already made.

Use finding-saved-videos-and-creators only when the request calls for evidence from bookmarks. Remembering something within this chat requires no bookmark lookup or change. When supporting another task, reuse suitable evidence, search only for gaps within the agreed scope and return the picks to it.

Clarify conflicting requirements first. For similar videos, follow “Find more like a chosen video” below. Otherwise, a requested range ("all kinds", "a variety", "broadly"), a specific scene, format or purpose, or a previously agreed direction is enough. State the scope in one sentence.

A topic or product alone sets no direction, even with "find references" or with only platform, date or view limits: ask in one message whether to search broadly now or narrow it down together, and end the turn without searching. Apply those limits once the direction is set. When they choose to narrow it down, ask one focused question per turn and search once the direction is set.

For everyday judgments such as "good references" or "good reactions", use fit to the user's purpose and recorded engagement. Explain your choice without asking for a scoring system or inventing a numeric filter.

Ask before changing a requirement. A missing field alone does not require a question.

## Find more like a chosen video

For a topic or category match, its name can be enough. To match how a scene works, identify the action or transition. For example, “a reveal” names the effect. “The lid opens and the camera cuts inside” describes how to reproduce it.

1. Reuse the user's account or verified details. For any missing trait, get just that evidence about the original with explaining-video-content.
2. If you needed the original and could not verify the trait, end the turn before calling `search_live_posts`. Say what is missing and ask only for a short description of that moment.
3. Once you know what to match, use short search phrases for those traits. For structural matches, vary incidental details and use the user's topic when known. Include the original TikTok ID or Reels shortcode and previously shown IDs in `exclude_post_ids`. Explain which traits each pick shares and which remain unverified.

## Choosing references for a specific audience

Track country, language and cultural context separately. For US Spanish speakers, look for Spanish wording and independent clues such as US delivery terms. For audiences sharing a language, check regional expressions and the situations shown.

When the videos are in a language other than the one the user writes in, put the meaning in the user's language beside any original wording you show or quote. Mark machine transcripts and wording that needs a fluent speaker's review.

## Where to search

Follow listing-search-results for `search_live_posts`. For social videos, “Reels only” limits the search to Instagram. “Find Reels” keeps all available social platforms.

When you search, include the Meta Ad Library if the user wants examples of ads, the references are for an ad they are making or changing, or the task calls for comparing ads with everyday videos. Respect requests for just one source.

- If Popow cannot search the requested platform, report the gap. Use finding-videos-on-the-open-web only on explicit request.
- A follow-up searches the same platforms as the search it continues unless the user changes them.
- Report gaps in the results without exposing internal search errors or diagnostics.

## Write the search

Keep a short checklist in the user's language. Use only the requirements they stated.

- **Topic branches**: each alternative the user accepts, judged separately. "Using an astrology app or talking about their own sign" is two branches.
- **Required**: what every pick must have, such as language, creator-made UGC style or a named format.
- **Excluded**: topics or sources the user ruled out.

Separate what they are making from what they want to learn from other videos. Use their product and situation as context; require them in matches only when the request asks for that match. Keep the user's explicit requirements and relationships; never generalize them away to get more results. Keep production method or creator type when the user explicitly requires it, using available labels and disclosures to assess it. Before searching, check the checklist for assumptions the user did not state and fix them, even after announcing it.

Use listing-search-results for short phrases, source-specific filters and search coverage. Apply mandatory filters only. For TikTok and Instagram, if the first response has a next cursor, fetch one more page and judge both together. If that page fails, use the first response and report the gap. Never page Meta ads on your own.

## Judge each candidate

Check the caption or ad copy for written language. Use a speech excerpt for spoken language when available. A Spanish caption alone leaves the spoken language unknown. A Meta country filter narrows the search but cannot establish where an individual ad ran.

Judge the checklist from the returned fields. `is_promotional` and `vendor_metadata.is_paid_partnership` describe promotion, not the creator-made format. Then decide:

- **Include**: at least one branch ○, every required item ○, no excluded item ○.
- **Also worth a look**: at least one branch ○ and nothing × or excluded, but a required item unknown. Name the unconfirmed trait. If the user wants confirmed matches only, omit these candidates entirely, including from reply links.
- **Drop**: no branch ○, a required item ×, or an excluded item ○. Never drop for a reason not on the checklist.

Keep which branches matched; you will show them.

- Count only confirmed matches toward a requested number. For creative references, separate close matches to the whole execution from variants with one transferable element; say what transfers and what differs.
- A platform AI label or creator disclosure can establish AI-made visuals with attribution. Video analysis describes scenes, not the production method. AI editing alone does not establish generated visuals. A brand-provided trial link can establish collaboration without cash payment.
- When recency matters, request `dates` and check `published_at` for social posts. The search’s `observed_at` gives the time counts were checked. It cannot tell when views happened.
- Never call video analysis to screen search results.

## Too few matches

If search is unavailable, report the gap and stop. After a successful search, try simpler terms once only for a missing topic or too few candidates. Unconfirmed candidates count for this check: 10 confirmed and 15 unconfirmed meet a request for 20, so do not search again, even though the reply reports only 10 as matches. Use the same checklist and exclude posts already shown. Skip platforms that failed or returned nothing for every phrase.

Keep the agreed requirements and state any remaining gap.

## Read what viewers said

For requested reactions, reuse verified comments. If needed and available, call `read_live_comments` once for the selected TikTok and Instagram posts, taking up to 25 with the most comments. Record the situations, exact words and objections, treating `repeated_phrases` as part of the format. Use comments to explain a choice, never to disqualify it. Report any failure and continue.

## Explain the results

For another task, return selected videos, links, evidence and uncertainties without a separate display. For links only, give only the requested links. Otherwise use displaying-selected-videos for all relevant picks within the requested count and display capacity. Separate unconfirmed candidates according to its card or sheet guidance.

For recommendations, order social videos by views within each group. Label Meta ads separately and preserve their search order without implying performance. Group by content format unless the user asked for another axis. For each pick, write:

- `title`: a short one-line summary of the post from its returned fields, in the user's language.
- `reason`: the matched branches and what the user can borrow, in the user's language. When a comment supports it, quote it exactly in its original language with its likes. When the comment is in a language other than the one the user writes in, add its meaning in the user's language and shorten the quote to fit. Under 300 characters; cut a long comment with "…".

After `show_media`, highlight a few picks in the user’s language. Separate what the evidence shows from ideas to try. Skip unrequested tallies. Check any totals against the accepted IDs. When comments help, include a few exact excerpts with their own likes and post links.

- Lead with what fits, why, and what to borrow. Mention only gaps that affect the choice.
- For creator recommendations, follow displaying-selected-videos “By creator (cards)”. Leave account ownership unconfirmed unless the user requests external verification.

## Ideas built on references

When you propose an idea, hook or twist built on a reference:

- Link to the reference. For social posts, include available views with the observation date and the publication date when known. For Meta ads, give the ad start date (`vendor_metadata.start_date`) when available.
- When only its caption or returned fields describe the reference, say its opening and scenes are unconfirmed.
- Write what you change as a proposal, never as something the reference shows.
- Do not forecast from views how the user's video will perform, and do not rank ideas by a predicted result.

## Follow up

If the requested criteria are known, search with them even when the earlier post’s identity is uncertain. Before identifying a result as the original or attributing a user-confirmed scene to it, verify its original link or other unique evidence, even if only one result matches the name.

For follow-up searches, keep a video the user asks you to remember in this conversation. Do this silently, without a separate acknowledgment or an offer to save it. For an explicit request to save the video or use it across conversations, follow updating-bookmarks-and-notes. When the user restricts the reply to URLs or a no-match message, omit explanations and keep any required save failure notice brief, without repeating a link.

Answer questions about dates, counts and languages from the results you have. For questions about a chosen video’s opening, scenes, speech or editing, follow explaining-video-content instead of searching again. For more of the same, reuse the previous search and apply only the requested changes. If the user asks to widen the search, try new relevant phrases while keeping all active constraints. Recompute social `fields` from all active requirements and next steps. If the previous search returned a `next_cursor` and nothing but `fields` changes, repeat it with that value as `cursor`. If it was null and nothing changes, there is nothing to continue: try new relevant phrases. If that brings no new match either, say so and stop: do not fill the answer with videos you already dropped. For more Meta ads, follow the `search_live_posts` description. Any search without `cursor` is a new one: pass all previously shown post IDs in `exclude_post_ids`. If a filter-only change returns nothing, report it; do not rewrite the phrases. If the user asks for more like a pick they misidentified and only one shown pick could be meant, say so and use it. For "popular" social videos without a number, do not ask: state the recent range you use and order picks by recorded views.

Match the meaning of the request. A clear paraphrase can qualify without repeating the user's exact keyword.

## Carry a developed brief into the search

When the user developed a concept from comments, research or discussion, carry that idea forward instead of restarting from the product category.

- Keep the source observation separate from your interpretation. If selection depends on highly liked comments, check that comment's own reaction count and source; post reactions, repeated mentions and views do not show comment popularity. Do not present a derived concept as an actual comment or its popularity as proof an ad will work.
- Keep on the checklist the purpose, required hook or conflict, narrative relationships and any need for one complete video. Keep the human conflict and why the audience relates; generalize incidental settings, and do not require the source comment's exact scene or wording unless asked.
- For an ad reference built on a relatable hook, describe what the opening must show, how that situation creates a product need, and how product use follows. A quick demo alone does not meet a required hook. If the user wants one complete reference, do not substitute several partial videos.
- Search with phrases for the situation and content to match, not a transcript or reaction thresholds; judge each result against the checklist.

## Anti-Patterns

- Imposing a fixed shortlist size when the user gave none, or adding weak live picks to fill a number.
- Labeling unreviewed candidates unsuitable.
- Answering with a comment report instead of videos, or quoting a popular off-topic comment.
- Paraphrasing inside quotation marks, or naming who wrote a comment.
- Merging "A or B" into one topic, or including a video that shows an excluded topic because another branch matched.
- Repeating empty phrases unchanged.
- Showing dropped videos or presenting unconfirmed candidates as confirmed matches.
- Treating absence of an ad label as proof that a post is organic.
