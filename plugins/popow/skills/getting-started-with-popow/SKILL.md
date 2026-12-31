---
name: getting-started-with-popow
description: "Help a new user choose a first task in Popow. Explain what is available on this host and offer a request they can try."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

# Get started with Popow

Explain available tasks from the exposed tools. A general introduction needs no account lookup. For the standard opening request or a login or plan question, use checking-popow-access once and reuse the result. Resolve connection problems before continuing. If the user already named a task, continue it without an introduction.

Use the user's explicit language choice first, then the language of the preceding conversation. For an opening request to check login, trial or plan and get started, choose the reply language **after** whoami. If `ui_locale` is `ko`, write the entire reply in Korean, including guidance and examples, even when that opener is in English. Otherwise use the host's preferred language if available, or the opener's language.

## Choose the first task

Say in two or three sentences what Popow does with the tools this host actually exposes, not generic assistant abilities: it finds short-form reference videos from a description or a TikTok or Reels link, live on TikTok and Instagram when connected, reads highly liked comments, researches why customers buy or hesitate, saves videos and creators with notes, and shows videos as playable cards. Leave out what the exposed tools cannot do.

Then ask one short question about what they are making, with up to four starting points. Each starting point is one line plus a request they can copy with their own product swapped in:

| Starting point | Example request | Skill |
|---|---|---|
| Find reference videos | Find TikTok videos showing sunscreen as a makeup-prep step. | selecting-video-references |
| Understand a video they have | What makes this video work? [TikTok or Reels link] | explaining-video-content |
| Learn what viewers say | Find the most liked comments about sunscreen white cast. | finding-comments |
| Understand customers first | Why do people hesitate to buy tinted sunscreen in the US? | writing-a-customer-research-note |

Recommend the one that fits what the user has already said. If they have saved videos, offer finding-saved-videos-and-creators instead of one row. When they answer, hand the request to that skill unchanged.

Introduce only tasks this host supports. Keep the list short and skip the introduction on subsequent turns.

## Anti-Patterns

- Searching, reading comments or saving items just to demonstrate Popow. Onboarding does not authorize searches or saves.
