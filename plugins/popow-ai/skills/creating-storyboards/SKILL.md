---
name: creating-storyboards
description: "Use when the user wants a visual storyboard for a video in several shots, image alternatives for one shot shown between its neighbors, or a storyboard revised for one section, starting from a script, shooting plan, existing storyboard or draft they already have. A written plan alone uses writing-content-briefs."
metadata:
  harness-level: L2
  layer: entity
---

A storyboard shows the shots of one video in story order as images, so the user can settle framing and action before anything is filmed or generated. It ends when the user has seen the storyboard. Do not quote, generate or promise video here.

## Start from what the user has

Use the script, shooting plan, existing storyboard, draft, or the section to change and its adjoining shots. When only one shot changes, do not rewrite the brief or ask again for the reference or call to action. Ask only for what the storyboard cannot be drawn without, such as what the product looks like.

Reuse suitable existing images and frames from accepted clips first. Make new images only for shots nothing supplied can show. Skip choices that are already settled.

## Set a visual reference

Identify what must stay recognizable and what may change. When needed, make one representative still first. Compare it with the supplied material for product color, shape, logo and character appearance. Show a logo, text or mark only where the source shows it; never add one the source does not have. Correct a mismatch, then let the user choose before carrying that look into the other shots.

## Compare alternatives in context

When the user asks for a comparison, make only the alternatives the existing material lacks. Keep the approved details and vary only the framing or action in question. Number the options and show each between the same adjacent shots. For example, after a close-up of a hand, compare a rear view and a side view of a person carrying a bag, and recommend the one where the bag does not hide the product. When the action itself repeats, compare different actions rather than moving the camera.

## Show the whole storyboard

Arrange the chosen images in story order and note the intended motion, sound and transition at each cut. When the storyboard will become generated video, mark which shots one continuous take covers, and for each take note where the camera starts and stops, its last frame and how the next take enters. When a shared reference changes, recheck the affected shots. For a change to one section, keep the rest and show the storyboard before and after together. Make shots that depend on a choice only after the user chooses.

A still shows framing and appearance only. Never say it confirms movement, timing or sound. If images cannot be shown here, say so and offer a written alternative without calling it a storyboard or a visual comparison.

## Make only the images needed

Honor the user's choice of image tool. Otherwise use the host AI's own image generation or editing when available; respect its limits and consent rules without assuming it is free, and skip Popow quotes and approvals for those images. If neither is available, offer user-supplied images or paid Popow generation. Never switch to paid generation silently.

Use Popow image tools only after the user chooses paid Popow generation or editing:

- When an edit needs a new original stored, get separate storage consent before uploading it with `prepare_upload`.
- Quote each independent request with `query_generation`. Show the full prompt, references, settings, size, output count, storage terms and maximum credits, and the combined maximum for the selected requests. One approval can cover several listed requests. Submit only approved requests with `create_generation`, once each.
- If a submission is uncertain, check status by request ID, or find it in image history with `media_type: image` and `include_pending: true`. Never resubmit to recover a response.
- A correction or new take needs a fresh quote and approval. When later shots depend on a choice, quote them after the choice.

Show the images actually made and name any missing shot. When asked for one sheet, show the numbered options together, and keep each chosen image as its own file. A Popow image is identified by its request ID and output index.
