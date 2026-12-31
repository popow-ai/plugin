---
name: checking-account-profiles-and-posts
description: "Report a TikTok or Instagram account’s current profile and follower count. Include the account’s own recent posts when requested, with dates, views and links."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

`read_live_creator` reads accounts from the platform at request time, several accounts of one platform per call. Without it, say live account lookup is not connected; a video search result's creator fields and Popow's stored creator values are not a substitute.

## 1. Settle the accounts

- From a search result: pass that video's `platform` and `creator.handle` unchanged.
- Named by the user: pass the handle or profile link they gave. If they gave only a display name, or the platform is unclear, ask which account instead of guessing a handle.
- Several accounts: check only those selected by the user or shortlisted for the task. Never look up every creator just because they appeared in search results.

Pass the accounts in `accounts`, grouped by platform, as many per call as that input accepts. A call costs the same however many accounts it reads, so do not call once per account.

## 2. Choose the lookup scope

- Bio, follower count or other account facts only: omit `recent_posts`.
- Recent posts: pass the number the user asked for. There is no default; if they asked for "recent posts" without a number and the number changes the answer, ask.
- Posts that name a brand or product: also pass `mention_words` with its name and spellings.
- `recent_posts` and `mention_words` apply to every account in the call. Put accounts that need different values in separate calls.
- Request once. Do not call again to "check" a result; a repeat call is billed and reads the same profile.

## 3. Report what was read

When supporting another task, return the requested evidence, source and limitations to it. Give a standalone report only when requested.

`results` holds one entry per account, in the order sent, and the account's values are in its `read`. An entry whose `read` is null was not read: report its `error` as worded and keep the other accounts' results.

Give the account handle, profile link, follower count and observation time (`observed_at`). When the user asks for the bio, quote the original text. When checking a candidate requirement, quote only the part needed to support the decision.

For each post, give its original link, author, publication date, views, likes and comments. State how many posts were read against how many were requested, whether they were confirmed as the newest (`recent_posts.complete`), and every limitation in `limitations`. When the user asks for Instagram posts, identify them as Reels.

Keep live values apart from stored ones: a follower count from an earlier search or a saved video was recorded then, and this one is what the platform returned now. Publication date and observation time are different facts; give both when the user compares numbers.

When this account came from a search result, compare `account.platform_account_id` with that result's `creator.platform_account_id`. If they differ, the handle now belongs to another account: say so and do not merge the two.

## Anti-Patterns

- Treating the videos a search returned for an account as its newest posts.
- Filling a missing follower count, date or view count from another platform, a stored value or an estimate.
- Judging whether the creator fits a brief, deduplicating a list, or drafting outreach here; hand those back to the request that needs them.
