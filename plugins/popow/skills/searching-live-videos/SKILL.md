---
name: searching-live-videos
description: "Use with finding-references for every video reference request, whatever platform it names, when search_live_posts is connected; alone only when the user limits the search to live results: social video and Meta ad searches, short search phrases, a written checklist to judge each result, one gap-filling search, viewer reactions when requested, and grouping them for show_web_videos."
metadata:
  harness-level: L2
  layer: entity
---

finding-references "Where to search" owns when to search one side only, and its "Before searching" owns when to ask first.

## 1. Write the checklist first

Before searching, write the checklist from the user's request, in their language, and keep it for the whole task:

- **Topic branches**: each alternative the user accepts, judged separately. "Using an astrology app or talking about their own sign" is two branches.
- **Required**: what every pick must have, such as language, creator-made UGC style or a named format.
- **Excluded**: topics or sources the user ruled out.

Keep this brief and use only requirements the user stated.

## 2. Search

When all the Instagram search terms are `@handles`, choose by what the user wants to find. For an account’s own posts, follow looking-up-creators. For Reels where others tagged the account on Instagram, follow reading-tagged-posts. For related videos using the handle as a keyword, use `search_live_posts`.

Use short phrases people in the intended audience use for the situation or action. For Spanish speakers in the US, try “rutina antes de dormir” for a bedtime routine. Include a product name only when the search is about that product.

- **Social videos**: search once, covering every angle in that single call: each extra call costs a full judging round. Omit `platforms` unless the user restricts the platforms. Apply requested date, view and duration limits through `conditions`. Judge language and location from the results.
- **Meta ads**: pass `platforms: ["meta"]`. For Meta ads alone, skip social search. For both, search each source separately. Search ads by what is advertised, the product or category in two or three words (“protein shake”, “app para estudiar”), not by the situation phrases used for social videos. Map the requested country to `country` (US for the example above). Leave it unset for language alone. Match `active_status` and `media_type` to the request. The defaults cover active video ads. Flag any requirement you cannot verify.
- **One advertiser’s ads**: pass the page ID or Ad Library advertiser link as `advertiser`. For a brand name alone, use `search_live_advertisers` first. Choose the page as that tool describes and name the page you used. Add a phrase only to narrow that advertiser’s ads.

Start with the default page count. A response holds up to 80 results and may be cut earlier. Judge the results that came back; do not page through a cut response on your own. Only when the user asks for more results, keep the page count and pass `exclude_post_ids`.

## 3. Judge every result

Check the caption or ad copy for written language. Use a speech excerpt for spoken language when available. A Spanish caption alone leaves the spoken language unknown. A Meta country filter narrows the search but cannot establish where an individual ad ran.

Judge the checklist from the returned fields. `is_promotional` and `vendor_metadata.is_paid_partnership` describe promotion, not the creator-made format. Then decide:

- **Include**: at least one branch ○, every required item ○, no excluded item ○.
- **Also worth a look**: at least one branch ○ and nothing × or excluded, but a required item unknown. Name the unconfirmed trait.
- **Drop**: no branch ○, a required item ×, or an excluded item ○. Never drop for a reason not on the checklist.

Keep which branches matched; you will show them.

## 4. Fill gaps once

Check the overall status and `limitations` alongside each platform and phrase in `queries`. Advertiser-only searches can omit query rows. Keep usable results from partial searches. If a search failed or ads were skipped, report the gap in what you could verify. Even a phrase marked `no_results` can have unreadable ads. For a genuine empty Meta search, state the filters that returned no matches and wait for the user to change them.

Search once more in plainer terms only if a requested topic has no relevant candidates or the user asked for more than you found. Unconfirmed candidates count for this check: 10 confirmed and 15 unconfirmed meet a request for 20, so do not search again, even though the reply reports only 10 as matches. Skip platforms that failed or returned nothing for every phrase.

## 5. Read what viewers said

For this step, use only TikTok and Instagram picks. Skip it if there are none. Only when the user asks for comments or viewer reactions and `read_live_comments` is connected, choose your picks as in step 6, then call it once; with more than 25 picks, send the 25 with the most comments. From each post note the situations, exact words and objections viewers bring up; treat `repeated_phrases` as part of the format. Comments explain why a pick is worth borrowing; the result is still the posts. Comments never decide whether a post passes, and a post without usable comments stays. If the call fails, say so and continue.

## 6. Show grouped picks

Show all relevant candidates up to 50 cards or the user’s requested count, whichever is lower. Put candidates with unconfirmed requirements in the “Also worth a look” section (`adjacent`) defined in showing-videos. The reply names a few highlights. The cards hold the rest. Order social videos by views within each group. Label Meta ads separately and preserve their search order without implying performance. Group by content format (app review/demo, POV skit, sign-by-sign list, meme/text card…) unless the user asked for another axis, such as branch. Then make one `show_web_videos` call (showing-videos) with, for each pick:

- `title`: a short one-line summary of the post from its returned fields, in the user's language.
- `reason`: the matched branches and what the user can borrow, in the user's language. When a comment supports it, quote it exactly in its original language with its likes. Under 300 characters; cut a long comment with "…".
- `group`: the group label.

On the TikTok and Instagram recommendations you choose from this live search, set `from_live_search: true` in `show_web_videos`. With preparation enabled, the display returns a `preparation` receipt. Report any failure. Display is the final tool call for this recommendation.

After the call, explain the useful patterns and what the user can borrow. When comments help, include a few exact excerpts with their own likes and post links.

## Anti-Patterns

- Answering with a comment report instead of videos, or quoting a popular off-topic comment.
- Paraphrasing inside quotation marks, or naming who wrote a comment.
- Merging "A or B" into one topic, or including a video that shows an excluded topic because another branch matched.
- Repeating empty phrases unchanged.
- Showing videos you dropped, or mixing `adjacent` videos into the main groups.
- Treating absence of an ad label as proof that a post is organic.
