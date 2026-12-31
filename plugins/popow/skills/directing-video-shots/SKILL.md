---
name: directing-video-shots
description: "Turn a storyboard or script into a shooting plan for AI video. Decide which shots to generate together, where to cut and how much of each take to use in the edit."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

A take is one generated clip. Map the approved shots to takes before writing prompts or estimating the number of clips. Keep the shot order, dialogue, timing and required cuts. Mark existing footage for reuse and leave it out of the generation count.

## Follow the camera

Keep continuous action with the same people and setting in one take, even across storyboard panels or a camera move. Split only at an edit, such as a cut on a blink, a whip pan hiding a cut, an insert close-up or a change of angle. A blink or pan alone need not break the take.

## Fit the model

Use known limits or check list_generation_models for the selected video model when needed. Choose a supported duration that covers the action and mark the portion to keep. If no model is chosen, give target lengths and flag what still needs checking. If a continuous take exceeds the limit, propose a compatible model or a specific change to the edit or timing. Get agreement before changing the plan.

## Hand off the plan

Give the number of new takes and map each to its shot numbers, generation length, usable time range, first frame, action and camera movement, last frame and transition. Check that the action, eyeline and screen direction match across cuts. Flag unresolved constraints before any quote. For a plan alone, stop here.

For example, tracking a runner from the doorway to the finish line is one take. A cut to a close-up of the stopwatch starts another.

## Anti-Patterns

- Avoid stitching separate generations of the same framing. Faces, clothing and light can shift even with the same starting image.
- Never split at the time limit just to fit.
