---
name: drawing-storyboard-frames
description: "Draw an image storyboard for an approved script. Compare framing, action or continuity while preserving the story, lines and shot order."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

A storyboard shows the shots of each video in story order as images, so the user can settle framing and action before anything is filmed or generated. It ends when the user has seen the storyboard. Do not quote, generate or promise video here.

## Settle the visual choices

If the user wants new advertising ideas, scripts or hooks in the boards, return to the workflow for that deliverable before drawing. If the request leaves both interpretations equally plausible, ask whether to keep the script or develop new openings. When illustrating a planned cut, return the images to the calling workflow.

Work from the script, shooting plan, storyboard or draft. Preserve the approved story, lines and shot order. For a single change, use that shot and its neighbors. Ask only for missing details needed to draw the shots, such as what the product looks like. If the look is open, propose a style for one representative shot.

Reuse suitable existing images and frames from accepted clips first. Make new images only for shots nothing supplied can show. Skip choices that are already settled.

## Set a visual reference

Use the chosen reference for each video's composition, palette and drawing technique. Keep that look through its ending. Use original characters and leave out the reference's branding. Apply brand assets or style constraints only when explicitly specified, preserving the supplied product and any required mascot. Do not request a brand style by default.

Identify what must stay recognizable and what may change. When needed, make one representative still first. Compare it with the supplied material for product color, shape, logo and character appearance. Show a logo, text or mark only where the source shows it; never add one the source does not have. Correct a mismatch, then let the user choose before carrying that look into the other shots.

When you pass an image to an image tool as the reference for another shot, say what to carry over and what to leave behind. Its props, background and on-screen text can follow into the new image: a wall clock in the reference can reappear in a shot set at another hour.

## Compare alternatives in context

When the user asks for a comparison, make only the alternatives the existing material lacks. Keep the approved details and vary only the framing or action in question. Number the options and show each between the same adjacent shots. For example, after a close-up of a hand, compare a rear view and a side view of a person carrying a bag, and recommend the one where the bag does not hide the product. When the action itself repeats, compare different actions rather than moving the camera.

## Client HTML storyboard

Use this section only for a storyboard to hand to a client or a comparison of several videos. If the user requests another format, use that instead. For other requests, such as comparing options for one shot, skip this section and follow Show the whole storyboard. For the HTML, read and copy assets/storyboard.html from this skill. If that file cannot be read, build the HTML from the items below. Deliver one HTML file that opens in a browser with all images embedded. Escape text and attribute values, use verified web links and image data, and remove unused placeholders.

1. Lead with the title, placement, duration and a one-line brief. For multiple versions, summarize what varies, each opening, style, total and hook length. Show the openings in order, then the common body and call to action once. Keep differing shots with their version.
2. Pair reference and proposed shots by action, up to five pairs per grid. Align them vertically on desktop and side by side on phones. Include source links, scene roles, source times, proposed intervals, images and one-line actions. Mark approximate times with ≈ and label generated images. Without a verified source frame, show only its link and observation. Mark unmatched shots as new. Without any reference, omit the source row and lay out just the proposal.
3. Under each section add expandable script and shooting notes with dialogue, on-screen copy, translations where needed and direction per shot. Include a separate collapsed session gallery only for screenshots supplied for sharing. Keep sound design, transitions, takes, prompts, request IDs and generation details in separate internal production notes.
4. Open offline at desktop and phone widths. Verify order, uncropped images, pairing and expandable details.

## Show the whole storyboard

Arrange the chosen images in story order and note the intended motion, sound and transition at each cut. When the storyboard will become generated video, mark which shots one continuous take covers, and for each take note where the camera starts and stops, its last frame and how the next take enters. When a shared reference changes, recheck the affected shots. For a change to one section, keep the rest and show the storyboard before and after together. Make shots that depend on a choice only after the user chooses.

For ads, check text, faces and key product details against the placement's current overlay guide or preview. Flag likely overlaps and move affected elements before delivery. Without a guide or preview, mark safe-area verification pending in the notes. Never assume fixed margins across platforms.

Before showing the storyboard, compare each image with its shot in the script or plan it is drawn from. Everything written as on screen must appear as written, down to any text, time or number. Where they differ, correct the image. When the correction needs a paid generation the user has not approved, or the image cannot be corrected here, show what differs and ask the user how to proceed. Never present a mismatched image as showing the shot.

## Anti-Patterns

A still shows framing and appearance only. Never say it confirms movement, timing or sound. If images cannot be shown here, say so and offer a written alternative without calling it a storyboard or a visual comparison.

## Put image files in storyboard documents

Whenever you create or revise a storyboard document, assume the user may share it later, even if they never mention sharing. Embed or attach each image file so anyone who can open the document can see the shot after the temporary link expires. For each Popow image, including one made earlier, get a fresh link with `get_generation` and download the file. Keep temporary links out of the document.

If this host cannot download the files, show them with `show_media` and list each shot with its image's temporary link from outputs, because some hosts cannot show the card. Ask the user to save each image from the card or the link and attach the files here. Keep these links in the chat only. If one expires, call `get_generation` again with the same request ID and use the image whose `output_index` matches the one first chosen. Match each attached file to its shot by looking at it, not by its file name.

Before handing over the document, check that every shot has its image and that the order matches the storyboard. While an image is missing, name the shot and say the document is not ready to share.

## Make only the images needed

Honor the user's choice of image tool. Otherwise use the host AI's own image generation or editing when available; respect its limits and consent rules without assuming it is free, and skip Popow quotes and approvals for those images. If neither is available, offer user-supplied images or paid Popow generation. Never switch to paid generation silently.

Use Popow image tools only after the user chooses paid Popow generation or editing:

- When an edit needs a new original stored, get separate storage consent before uploading it with `prepare_upload`.
- Quote each independent request with `quote_image`. Show the full prompt, references, settings, size, output count, storage terms and maximum credits, and the combined maximum for the selected requests. One approval can cover several listed requests. Submit only approved requests with `create_image`, once each.
- If a submission is uncertain, call `get_generation` with the request ID. If the ID is missing, use `list_generation_history` with `media_type: image` and `include_pending: true`. Never resubmit to recover a response.
- A correction or new take needs a fresh quote and approval. When later shots depend on a choice, quote them after the choice.

Show the images actually made and name any missing shot. When asked for one sheet, show the numbered options together, and keep each chosen image as its own file. A Popow image is identified by its request ID and output index.
