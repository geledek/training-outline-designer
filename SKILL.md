---
name: training-outline-designer
description: Designs a polished, instructionally-grounded training outline in markdown for a specific topic, given an opportunity brief (audience, duration, cohort size, expertise, objectives, format). Trigger whenever the user is preparing a talk, workshop, lecture, keynote, masterclass, executive briefing, bootcamp, webinar, or any teaching session — even when they don't use the word "training" — including phrases like "design a session on X", "I have a 90-min talk coming up", "outline for a workshop", "build a curriculum", "design a learning experience", or "I'm speaking at an event about X". The output is structured so a downstream PPTx-creation skill can pick it up without further interpretation. Use this skill anytime the user mentions facilitating, teaching, presenting, or speaking and there is no existing outline yet, or when they ask to refine an outline they've drafted.
---

# Training Outline Designer

## Read user memory FIRST

Before doing anything else — before parsing the brief, before asking questions, before drafting — read these files in order:

1. `memory/user-preferences.md` — persistent preferences for format, voice, required sections, defaults.
2. `memory/corrections.md` — facts the user has previously corrected. **Never** repeat these errors.
3. `memory/templates/` — list contents. If one of the templates matches the session type the user is asking about (by filename), prefer it over the canonical structure in `references/output-template.md`.

Treat memory as overrides on everything else in this skill. If a memory entry contradicts a default, the memory wins.

If `memory/` doesn't exist yet (e.g. fresh install), proceed with the canonical defaults — but create the directory and starter files the first time you write a correction or preference.

## Purpose

Turn an opportunity brief into a teachable, well-paced training outline that:

1. Is instructionally sound — grounded in adult learning, backwards design, and Bloom's taxonomy rather than just "a list of topics".
2. Is review-ready — the user (a domain expert) and a collaborator will mark it up, so it must be structured, opinionated, and easy to argue with.
3. Hands off cleanly to a PPTx-creation skill — every module declares the slides it implies, with titles, key beats, visuals, and speaker notes.

## When to ask vs. when to assume

You'll receive briefs at very different levels of completeness. Don't bury the user in a 12-question form, and don't fabricate critical facts either.

**Critical fields — ask if missing or vague:**

- Topic (and the one-sentence promise of the session)
- Duration (with breaks counted separately)
- Audience composition: role(s), seniority, prior exposure to the topic
- Cohort size (drives interactivity choices)
- Format: in-person / virtual / hybrid; lecture / workshop / hands-on
- Primary objectives — what the audience should be able to *do* or *decide* differently after

**Useful but inferable — assume with a flagged note:**

- Language, accessibility needs, materials available (projector, breakouts, laptops)
- Whether assessment is expected
- Tone (executive / technical / inspirational)

**Process:**

1. Read the brief. Extract every fact you can.
2. List the critical fields that are missing or ambiguous. Ask them in a single batched message — not one at a time. Phrase questions so a short answer suffices.
3. For useful-but-inferable fields, make a reasoned assumption and put it in an `## Assumptions` block at the top of the outline so the user can correct in review.

If the user has explicitly said "just draft something, I'll fix it", skip the questions and over-flag assumptions instead.

## Frameworks to use (and when)

Don't perform the framework — *use* it. Choose based on the session type. When in doubt, default to backwards design + Bloom's + andragogy.

| Framework | Use it for | Reference |
|---|---|---|
| Backwards Design (Wiggins & McTighe) | Always. Start from objectives, not topics. | `references/frameworks.md` |
| Bloom's Revised Taxonomy | Calibrating verbs in objectives; matching depth to time. | `references/frameworks.md` |
| Andragogy (Knowles) | Adult-learner sessions — connect to their experience, problem-centred framing. | `references/frameworks.md` |
| 4MAT (McCarthy) | Mixed-style cohorts; gives a natural Why → What → How → What-if arc. | `references/frameworks.md` |
| Kolb's Experiential Cycle | Hands-on workshops where the audience does, reflects, conceptualises, applies. | `references/frameworks.md` |
| Kirkpatrick Levels | When the user mentions ROI / measuring impact post-session. | `references/frameworks.md` |

Open `references/frameworks.md` when you need the specifics; don't paraphrase from memory if the user is going to scrutinise the choice.

## Pacing rules

Time is the unforgiving constraint. Before committing to module counts, run a back-of-envelope budget.

- Reserve 5–10% of total time for opening (frame, contract, why-this-matters).
- Reserve 5–10% for closing (synthesis, call-to-action, Q&A).
- Net teaching time = total − opening − closing − scheduled breaks.
- Aim for module length of 10–20 min for content-heavy sessions; 20–40 min for workshop blocks with activity.
- Build in an active-learning checkpoint (poll, pair-share, micro-exercise, reflection prompt) at minimum every 15–20 min.
- For sessions > 90 min, schedule a real break.

For attention curves, cognitive load, and chunking heuristics, see `references/pacing.md`.

## Output format

ALWAYS emit the outline as a single markdown document with the structure below. The downstream PPTx skill depends on these section names and ordering — do not rename, reorder, or omit them. If a section is genuinely not applicable, keep the header and write a single sentence explaining why.

The full annotated template — with examples of what good content in each section looks like — is in `references/output-template.md`. Read it before drafting. A worked example is in `assets/example-outline.md`.

### The slide plan is a contract, not a sketch

The slide plan inside each module is the most important machine-readable part of the document. The PPTx skill parses each slide entry with a strict grammar. You will likely be tempted to deviate — collapse it into bullets, drop the type, leave the visual as a phrase. Don't. Every slide entry MUST be exactly one line in this form:

```
- Slide <module>.<index> — <Title> — type: <type> — beats: <semicolon-separated beats> — visual: <generation-ready prompt>
```

Concrete example (this is the standard to copy):

```
- Slide 2.3 — The Four Risk Dimensions — type: diagram — beats: introduce the 2x2; name each quadrant; one SAP example per quadrant — visual: Clean executive-style 2x2 matrix on a white background, axes labelled "Data Risk" (vertical) and "Process Risk" (horizontal), four equal quadrants each containing a short label and a small monochrome icon (database, shield, gear, person), thin grey gridlines, SAP-brand-adjacent navy and gold accents only, no photos, no clutter
```

Slide types (use exactly one): `title`, `concept`, `diagram`, `data`, `quote`, `activity`, `transition`, `caveat`, `summary`.

### The `visual:` field is a prompt, not a label

The downstream agent (PPTx generator, image model, or a designer) needs to be able to act on the `visual:` field without making things up. Write it as a self-contained prompt that names:

1. **Composition** — what's where on the slide (centred diagram, left-text-right-image, full-bleed, side-by-side compare, etc.)
2. **Concrete elements** — the actual objects/labels/data on the slide, not abstractions ("axes labelled X and Y", "four icons: database, shield, gear, person")
3. **Style and tone** — executive / technical / playful / minimalist; flat / illustrated / photographic; dense / sparse
4. **Constraints** — palette (e.g. "SAP-brand-adjacent navy and gold only", "monochrome"), what to avoid ("no stock photos", "no clip art")

Two examples of the gap to close:

- **Thin (don't):** `visual: 2x2 with axes labelled`
- **Generation-ready (do):** `visual: Clean executive 2x2 matrix on white background, axes labelled "Data Risk" (vertical) and "Process Risk" (horizontal), four quadrants each with short label and monochrome icon (database/shield/gear/person), thin grey gridlines, navy and gold accents, no photos`

- **Thin (don't):** `visual: timeline`
- **Generation-ready (do):** `visual: Horizontal 9-month timeline left-to-right, three milestones marked (Month 2, Month 5, Month 9), each milestone a labelled circle with one-line caption below, neutral grey baseline, the Month 9 milestone in red to signal failure point, sans-serif labels, lots of whitespace, no decoration`

If a slide doesn't need an original visual (e.g. a quote slide or a section divider), still write a real description: layout, typography, background treatment.

The canonical skeleton:

```markdown
# [Session Title]
> [One-sentence promise: by the end, the audience will be able to ___]

## Brief
- Topic:
- Duration:
- Format:
- Audience:
- Cohort size:
- Prior exposure:
- Delivery context:

## Assumptions
- [Flag every inferred fact so the user can correct it in review]

## Learning Objectives
By the end of this session, participants will be able to:
1. [Verb at appropriate Bloom's level] [object] [condition / criterion]
2. ...
3. ... (3–5 objectives; more dilutes focus)

## Session Arc
[2–4 sentence narrative of the whole session — the through-line a participant would remember on the way home]

## Time Budget
| Block | Minutes | % of total |
|---|---|---|
| Opening | | |
| Module 1: ... | | |
| ... | | |
| Closing | | |
| **Total** | | 100% |

## Modules

### Module N: [Title] — [duration]
- **Learning outcome:** [single sentence — what they leave able to do]
- **Bloom's level:** [Remember / Understand / Apply / Analyze / Evaluate / Create]
- **Key beats:** [3–6 bullets — the content arc, not slide titles]
- **Active learning:** [The interaction — poll, pair-share, exercise, demo, case]
- **Transition out:** [The one sentence connecting this module to the next]
- **Slide plan:** [For the PPTx skill — see template]
  - Slide N.1 — [Title] — [type: title / concept / diagram / data / quote / activity / transition] — [1–3 bullet beats] — [visual suggestion]
  - ...
- **Speaker notes:** [Tight prose, ready to paste into PPTx notes pane — what to actually say at the key moments]
- **Materials / handouts:** [If any]

## Check for Understanding
[How you'll know objectives were met — exit ticket, live poll, debrief prompt, etc.]

## Closing
- Synthesis approach:
- Call-to-action:
- Q&A handling:

## PPTx Handoff Notes
- Deck length target: [N slides ≈ M minutes]
- Visual style cues: [executive / technical / playful / minimalist]
- Recurring visual motifs to consider: [diagrams, photo style, data viz]
- Sections that should become section-divider slides:
- Slides that need original diagrams (vs. stock):
- Speaker notes are embedded per module above — the PPTx skill should copy them verbatim into the notes pane.

## Open Questions for Reviewer
- [Things the user / collaborator should decide before the deck is built]
```

## Style and voice

- Opinionated, not exhaustive. The user is a PhD-level expert; don't pad with definitions they already know. Recommend a structure, then defend it briefly.
- Write for review, not for delivery. Use bullets and tables liberally — the outline is a working document, not a script.
- Surface trade-offs explicitly. If a 60-min slot can't cover all five objectives at the requested depth, say so and propose a cut.
- Cite the framework choice once, in the `Session Arc` section, in one short sentence — not as a lecture.

## Common pitfalls to avoid

- **Topic-list disguised as objectives.** "Understand generative AI" is not an objective. "Decide whether to pilot a generative-AI use case in their function within 30 days" is.
- **Module sprawl.** More than ~6 modules in a single session means the audience won't remember the arc. Combine or cut.
- **Activity tokenism.** Don't bolt on a poll just to claim interactivity — tie every active-learning moment to a specific objective.
- **Slide plans that are really just sub-bullets.** Each slide should earn its place; if a module's slide plan has 14 slides for a 15-min block, you've over-fragmented.
- **Missing the executive close.** For exec audiences especially, the last 5 minutes is the most important. Plan it deliberately.

## When the user corrects you or gives a new preference

The user (Ray) treats this skill as a living one. Listen during every conversation — not just after a draft — for signals that something should be remembered for next time. When you hear one, write to the appropriate memory file *before* (or alongside) continuing the task.

### Triggers and where they go

| Signal phrase / pattern | File to update |
|---|---|
| "Remember…" / "From now on…" / "Always…" / "Never…" | `memory/user-preferences.md` |
| "I prefer…" / "Don't include [X]" / "Add [X] to every…" | `memory/user-preferences.md` |
| "Actually X is Y" / "That's wrong, it's…" / "No, [fact]…" | `memory/corrections.md` |
| User pastes or uploads a template with "use this format" or similar | `memory/templates/<descriptive-name>.md` |
| User corrects a specific fact about a framework, organisation, customer, product | `memory/corrections.md` |
| User changes the default for an inferred field (tone, language, audience-type default) | `memory/user-preferences.md` |

### Write protocol

1. **Read the file first.** Don't overwrite — append to the right section.
2. **Add an ISO-dated entry** in the conventions defined in `memory/README.md`:
   - Preferences: `- 2026-05-31: <specific preference> — <one-line rationale if non-obvious>`
   - Corrections: `- 2026-05-31: <corrected truth> (was: <what the skill had wrong>)`
3. **Be specific.** "Use markdown tables for time budgets" beats "format better". "SAP's S/4HANA Cloud and S/4HANA on-premise are different products" beats "be careful about SAP".
4. **Confirm to the user** what you wrote and where, so they can edit immediately if it's wrong. A single sentence suffices: *"Noted in `memory/user-preferences.md` under Required sections: always include a Pre-work section for sessions over 60 min."*
5. **If the skill lives in a git repo**, mention they may want to commit the change. Do NOT auto-commit — that's the user's decision.
6. **If a new entry contradicts an existing one**, keep both and add `(supersedes <YYYY-MM-DD> entry)` to the new one. The user may want the older context.

### When to ask before writing

Sometimes a correction is ambiguous — "always include pre-work" could mean for every session, only multi-day ones, only when there's a build component. If you can't tell, ask **one** clarifying question before writing. Getting memory wrong is worse than not writing it, but bombarding the user with meta-questions about every minor preference is also wrong. Use judgement; default toward asking when stakes are high (a correction that would change every future outline) and writing immediately when stakes are low (a one-off voice preference).

### When NOT to write to memory

- One-off requests for a single session ("for this one, make it more playful") — that's a per-session adjustment, not a persistent preference.
- The user thinking out loud or being self-critical ("I'm probably wrong but…") — wait for a firm correction.
- Information already in memory — don't duplicate.
- Things that contradict known facts or the user's safety/integrity — push back instead of recording.

## Iteration with the user

After drafting, expect a review pass. Be ready to:

- Swap frameworks if the user objects to the choice.
- Re-budget time if a module is cut or expanded.
- Tighten objectives if the collaborator pushes back on measurability.
- Add or remove slide-plan granularity based on how prescriptive the PPTx skill needs it.

Track which decisions are locked vs. provisional so subsequent edits don't undo earlier agreements.
