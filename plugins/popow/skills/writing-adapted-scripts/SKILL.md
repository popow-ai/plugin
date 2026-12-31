---
name: writing-adapted-scripts
description: "Write a shootable script and scene table adapting a reference video to a chosen message. Include the opening, setup and caption."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

# Write an adapted shooting script

A content brief turns one reference video into a script the user can shoot. Adapt the hook to the user's field, follow through in the body and include the agreed call to action, if any. Keep the hook and call to action short. Adapt the body to the requested runtime.

## Settle the inputs

Keep the decisions already made in the conversation or enclosing brief. If the user asks you to decide the message, resolve that in the planning workflow before drafting here. Ask once for the remaining choices only the user can make and wait. Do not draft without the point.

- **Reference**: the video the user chose or asked you to choose. One reference supplies the hook and the flow. A second can supply a single named element only when the user asks for that.
- **What they are making**: the product, service or topic, the one point the video should get across, and who it is for.
- **Call to action**: keep the choice in the conversation or enclosing brief, including none. If the user delegates the choice, choose one that fits the goal and platform. Otherwise, when the choice is open, ask what viewers should do at the end or whether to omit it. For a missing detail such as the comment keyword, use the simplest option (the product name) without another question. Note it in Setup so the user can change it.

When the user named no length or platform, follow the reference's and say so in the brief.

### When the user asks which calls to action exist

Explain the kinds that fit their goal and platform in plain words, then let them choose:

- **Reach**: save the video, send it to someone, stitch or duet it.
- **Following**: follow, often tied to a next part; answer a question in the comments.
- **Leads**: comment a keyword to get a link or resource by direct message; send a direct message.
- **Purchase**: profile link, the platform's shop or cart, a discount code, a link in a pinned comment.

Say what each one needs before it works: a keyword-to-message reply needs an automation tool or manual replies, a shop call needs a tagged product, a code or resource has to exist. Say where it can sit: spoken, overlay text, the post caption or a pinned comment. One main call to action per video is the common practice; an early "save this" can support it. Do not quote conversion rates for a kind of call to action.

## Read the reference before writing

Reuse verified details and the user’s own descriptions, keeping their sources distinct. For a link or saved video with gaps, follow explaining-video-content only when the requested scope permits it. With a limit to saved notes or supplied evidence, work within it. A bookmark or note alone does not establish the scenes.

Work out four things:

- **Hook**: the opening line, overlay text and what is on screen, and what kind of opening it is (a result, a question, a relatable problem, a surprising claim).
- **How the body follows from the hook**: the beats in order and what each one does for the promise the hook made, such as naming the problem, showing the steps, proving the result or answering a doubt.
- **How it is shot**: talking to camera, screen recording, text only with a sound, props, cuts.
- **Why it works**: what makes viewers react, read from the analysis `keyPoint` and `centralAppeal` when the evidence has them. It can be the staging or the sound rather than the order of the beats. Keep it in the brief; when the brief changes it, say so in Setup.

Timed `transcription` utterances establish spoken lines and their order. A key-moment list does not establish order, and analysis text is not verbatim speech. Mark any beat you could not establish as unconfirmed rather than filling it in.

When nothing establishes how the reference opens, do not write a brief from its title or summary as if it followed the reference. Tell the user the opening could not be read and let them choose: describe the opening themselves, pick another video, or get a looser script based only on the summary.

## Carry the hook into the user's field

When the user has already said how they want the video to open or flow, follow that; the reference's structure below is the default when they have not.

The hook decides the rest. Keep the reference hook's shape and replace its subject with the user's. Name that shape to yourself first, such as "[tool] can now [surprising result]" or "I [result] with only [small means]", and write the new hook in the same shape. Do not move an idea from a later beat into the hook.

- **Same field**: keep the hook's wording pattern and change only what belongs to the other product or creator.
- **Different field**: move the hook over. Keep what makes it work (the kind of opening, its rhythm, the tension it sets up) and state it in the user's field, product and audience.

Then write the body so it delivers what that hook promised, in the reference's beat order. The body changes only as far as the new field requires: each reference beat becomes the matching moment for the user's product. Do not pick a body format from a list or add beats the reference does not have. If a reference beat has no honest equivalent for the user's product (for example proof of earnings they do not have), say so and ask what they can show instead of inventing it.

Check the result before answering: the body must make sense as the continuation of the new hook, and the call to action must follow from what the body showed. If the user's call to action does not fit the flow, say why and offer the closest fit, but keep their choice.

## Write the brief

Keep the brief short: one screen the user can shoot from, not a planning document. Use the content structure below.

```markdown
## <working title>

<length> · <platform> · [@creator](reference link)

**Hooks**

- **Hook A:** <spoken line, or overlay text for a video with no voice>

**Setup**

- <how to shoot it, taken from the reference; what changed from the reference>

| # | Time | Screen | Dialogue | Overlay text |
|---|---|---|---|---|
| 1 | 0–3s | <what is on screen> | <line said> | <text laid over the video> |

**Caption:** <post caption>
```

- **Hooks**: one hook. Add Hook B only when the user asks for a variant.
- **Setup**: one or two bullets. Add one more only for something the user must prepare before shooting, such as their own real numbers or screenshots, a discount code or message automation.
- **Dialogue and Overlay text**: keep what is said apart from what is written. Dialogue is the line said in the beat, on camera or as voice-over. Overlay text is laid over the video; write it on every beat where it shows, whether it appears once at the start or changes scene by scene. Leave a cell empty when the beat has none.
- **Table**: one row per beat in order: the hook rows first, then the body, then the call to action. Do not add section headings or a column for them. Times are approximate. Leave out the call-to-action rows when the user chose none.
- **Caption**: the description posted with the video, in one line with its mentions and hashtags, and the call to action when it lives there. It is not text inside the video.
- When a reference beat could not be established, end with one line naming it. Otherwise add nothing after the caption.

Rules for the content:

- Take product facts, benefits, audience, offers and usage only from the user, never from the reference or your own knowledge. Do not add medical, guarantee or result promises the user did not state.
- Do not carry over the reference's brand, product details, hashtags, handles, numbers or claims. Numbers and results shown on screen must be the user's own and real; mark them as a slot to fill, never as a made-up figure.

## Show the brief

Present the brief with the host's document, artifact or visualization capability when it fits the request; otherwise answer in Markdown. In every format keep the reference link and any supplied source links as links, and the unconfirmed beats. `show_media` displays videos, not the brief.

After the brief, the user can change the reference, hook, message, call to action or any beat; revise the affected parts and keep the rest. Do not search for more references unless asked.

## Anti-Patterns

- Asking for a video length before writing, or declining to write a brief for a short video.
- Padding the brief with a concept summary, reference analysis or shooting advice beyond Setup.
- Inventing a selling point, audience, reward, claim or number to make the brief feel complete.
