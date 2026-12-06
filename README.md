# AutoStudio

AI-assisted video production, built with Grok. From topic to delivery, in one flow.

AutoStudio is a video production tool by [JW Studio](https://www.jwstudio.app/). **The product itself is built with Grok** — design, code generation, and review all run through it. It pairs a human editor with AI across the steps that used to be slow or dependent on experience: writing the script, reading the structure of a video, cutting, and captioning.

## What it does

| Step | What AI handles | What the person does |
|---|---|---|
| Script | Drafts the hook, body, and close from a topic and direction | Edits and approves |
| Structure | Reads scene changes and key moments, gives the edit a basis | Confirms the read |
| Edit | Assembles a first cut from the script and structure | Refines the cut |
| Voice & captions | Generates narration and timed captions | Reviews accuracy |
| Review | Runs automated checks against saved production presets | Final sign-off |
| Delivery | Keeps script, video, voice, and captions on one timeline | Exports |

## Built with Grok

Grok is the model we use most, not the only one. Claude is used for longer design and review. Gemini and others are used when we want a second draft. A person confirms the result.

- **Design**: screen flow and component structure were worked out in conversation with Grok before any code was written.
- **Code generation**: the script, structure, edit, and caption modules were generated with Grok and then reviewed by hand.
- **Review**: Grok checks each generated cut against the production presets before a person signs off.
- **Iteration**: when a step changes, Grok updates the connected steps so the timeline stays consistent.

## Why it exists

Video production splits into work that is repetitive and work that needs judgment. AutoStudio takes the repetitive parts and the first pass of the judgment, so one person can produce at a level that used to take a team. Production standards are saved as presets, and every result passes an automated check before a person signs off.

## Status

In development. The product site is [jwstudio.app](https://www.jwstudio.app/).

## Built by

[JW Studio](https://www.jwstudio.app/) — planning and building AI video production tools, with Grok.
