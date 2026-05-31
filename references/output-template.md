# Output Template — Annotated

The canonical markdown structure the skill emits. This file annotates each section with what good content looks like and what the downstream PPTx skill expects to find.

---

## Header

```markdown
# [Session Title]
> [One-sentence promise: by the end, the audience will be able to ___]
```

- **Title.** Concrete and benefit-led. "Generative AI for SAP Finance Leaders: A 90-Minute Decision Framework" beats "Intro to GenAI in Finance".
- **Promise.** Single sentence. Begins with "By the end…". Names a behaviour, decision, or capability — not a feeling.

---

## Brief

```markdown
## Brief
- Topic:
- Duration:
- Format:
- Audience:
- Cohort size:
- Prior exposure:
- Delivery context:
```

Pure facts. The PPTx skill uses these to set defaults (deck length target, tone, density). If a field was inferred, it goes here as the inferred value AND is mirrored in `## Assumptions` below.

---

## Assumptions

```markdown
## Assumptions
- Audience assumed to be in-region (CET timezone) based on event location.
- Assumed no follow-on coaching — session must be self-contained.
- Tone assumed executive (not technical deep-dive) given C-suite cohort.
```

Every inferred fact, one bullet each. Bias toward over-flagging — the user can delete what doesn't matter.

---

## Learning Objectives

```markdown
## Learning Objectives
By the end of this session, participants will be able to:
1. **Distinguish** three patterns of enterprise GenAI adoption (build / buy / embed) and **identify** which fits a given business unit.
2. **Evaluate** a proposed GenAI use case against four risk dimensions (data, model, process, change).
3. **Decide** within 30 days whether to greenlight, scope-down, or kill at least one pending GenAI proposal in their portfolio.
```

- 3–5 objectives. More dilutes.
- Each starts with a Bloom's-aligned verb in bold.
- Each names a transferable behaviour — what they'll *do* after, not what they'll *know*.
- Avoid: understand, learn, know, be aware of, appreciate.

---

## Session Arc

```markdown
## Session Arc
A 4MAT-shaped arc: we open with a real failed GenAI rollout to anchor the *why*, teach a four-dimension risk framework as the *what*, work through two live cases as the *how*, then close with each leader committing to one decision on a real proposal (*what if*). Backwards-designed from the third objective.
```

2–4 sentences. Names the framework choice once, briefly. This is the through-line — what a participant would say if asked "what was that session about?" on the train home.

---

## Time Budget

```markdown
## Time Budget
| Block | Minutes | % of total |
|---|---|---|
| Opening | 10 | 11% |
| Module 1: The Failed Rollout | 15 | 17% |
| Module 2: Four-Dimension Risk Framework | 20 | 22% |
| Module 3: Two Live Cases | 25 | 28% |
| Module 4: Your Decision | 15 | 17% |
| Closing + Q&A | 5 | 5% |
| **Total** | **90** | **100%** |
```

Must sum to total. Percentages help the user spot imbalance at a glance. If a single module exceeds 30%, justify it in the module notes.

---

## Modules

```markdown
### Module 2: Four-Dimension Risk Framework — 20 min
- **Learning outcome:** Evaluate a proposed GenAI use case against data, model, process, and change risk dimensions.
- **Bloom's level:** Evaluate
- **Key beats:**
  - Why generic "AI risk" lists fail enterprises
  - The four dimensions, with one SAP-context example each
  - How to score a use case quickly (5-min triage)
  - Where the framework breaks (limitations, honest)
- **Active learning:** 4-min pair-share — pick a use case from your own org and score one dimension. Then 2-min share-out.
- **Transition out:** "You now have the framework. Let's see it survive contact with two real cases."
- **Slide plan:**
  - Slide 2.1 — Module 2 Divider — type: transition — beats: name the module; one-sentence promise — visual: Full-bleed dark navy background with large light-grey numeral "2" left-aligned, module title "The Four Risk Dimensions" in white sans-serif beside it, generous whitespace, no other elements
  - Slide 2.2 — Why Generic AI-Risk Lists Fail Enterprises — type: concept — beats: legacy lists optimise for media risk; enterprises need operational risk; the gap costs months — visual: Side-by-side compare slide, two stacked columns labelled "Media-risk lens" and "Enterprise-ops lens", each with 3 short bullets in plain black text on white, thin vertical divider, no icons, no decoration
  - Slide 2.3 — The Four Risk Dimensions — type: diagram — beats: introduce the 2x2; name each quadrant; one SAP example per quadrant — visual: Clean executive 2x2 matrix centred on white, axes labelled "Data Risk" (vertical) and "Process Risk" (horizontal), four equal quadrants each with short label and one monochrome line-icon (database, shield, gear, person), thin grey gridlines, SAP-brand-adjacent navy and gold accents only, no photos, no clutter
  - Slide 2.4 — Dimension 1: Data — type: concept — beats: provenance; sensitivity; freshness — visual: Data-flow diagram with SAP S/4HANA logo at centre as a hub, arrows flowing out to four labelled satellites (provenance source, sensitivity classifier, freshness gate, model consumer), monochrome navy-on-white, thin lines, sans-serif labels, no decoration
  - Slide 2.5 — Dimensions 2–4: Model / Process / Change — type: concept — beats: model risk in one line; process risk in one line; change risk in one line — visual: Three horizontal rows on white, each row a small icon (chip / workflow / people) on the left and a one-sentence label on the right, parallel structure to slide 2.4, navy-and-gold accents
  - Slide 2.6 — 5-Minute Triage — type: activity — beats: pair-share instructions; scoring rubric; timer cue — visual: Activity slide split top/bottom, top half a large 5:00 countdown clock graphic, bottom half a simple 4-row scoring rubric table with columns "Dimension / Score 1–5 / Note", instruction text in red at very bottom: "5 min · pair with neighbour"
  - Slide 2.7 — When This Framework Breaks — type: caveat — beats: novel modalities; agentic systems; multi-tenant data — visual: White slide with three short caveat bullets in dark grey, a small warning-triangle icon in amber at top-left, no other graphics, deliberately understated to signal honesty
- **Speaker notes:** Open with the failed-rollout from Module 1 — connect that failure to the data dimension specifically. On the triage slide, walk the room through one example before launching the pair-share. On the limitations slide, be honest — the audience is senior and will respect candour more than a varnished pitch.
- **Materials / handouts:** One-page scoring rubric (PDF, pre-printed for in-person or shared link for virtual).
```

**Slide plan grammar** (what the PPTx skill parses — each slide is exactly one line):

```
- Slide <module>.<index> — <Title> — type: <type> — beats: <semicolon-separated beats> — visual: <generation-ready prompt>
```

Slide types (use exactly one): `title`, `concept`, `diagram`, `data`, `quote`, `activity`, `transition`, `caveat`, `summary`.

**Visual prompt standard.** The `visual:` field is the part most likely to be skimped on, and the part the next agent depends on most. Write it as a self-contained prompt covering composition, concrete elements (labels, icons, data), style, and constraints. Examples:

- Bad: `visual: framework diagram`
- Good: `visual: Clean executive 2x2 matrix on white background, axes labelled "Data Risk" (vertical) and "Process Risk" (horizontal), four quadrants each with short label and monochrome icon (database/shield/gear/person), thin grey gridlines, navy and gold accents only, no photos`

- Bad: `visual: timeline`
- Good: `visual: Horizontal 9-month timeline, three milestones at Month 2 / 5 / 9, each a labelled circle with one-line caption beneath, neutral grey baseline, Month 9 marker in red to signal failure point, generous whitespace`

- Bad: `visual: title slide`
- Good: `visual: Title-only slide, dark navy background, session title in large sans-serif white text centred, presenter name and event in small grey beneath, no other elements`

Speaker notes are tight prose, 3–6 sentences, ready to paste into PPTx notes pane.

---

## Check for Understanding

```markdown
## Check for Understanding
- **In-session:** Each participant submits a single sentence on the pair-share scoring (Module 2) — used in real time to gauge whether to extend or compress Module 3.
- **Exit ticket:** 3-question form — (1) which use case did you decide on? (2) what's your next concrete action? (3) what did we get wrong?
```

Names the evidence. Tied to objectives.

---

## Closing

```markdown
## Closing
- **Synthesis approach:** Re-show the four-dimension framework with each live case mapped on it — visual closure.
- **Call-to-action:** Each participant names one proposal they will decide on within 30 days, written on a card / typed in chat.
- **Q&A handling:** Hold for the final 5 min only; encourage offline contact for deeper questions to protect the close.
```

---

## PPTx Handoff Notes

```markdown
## PPTx Handoff Notes
- Deck length target: ~22 slides (90 min / ~4 min per slide average, fewer for activity slides).
- Visual style cues: Executive, restrained, SAP-brand-adjacent. Lots of whitespace, one idea per slide, sans-serif.
- Recurring visual motifs to consider: The 2x2 framework reappears as both diagram and summary — make it iconic.
- Sections that should become section-divider slides: One per module.
- Slides that need original diagrams (vs. stock):
  - 2.3 (Four dimensions 2x2)
  - 2.4 (Data flow with S/4HANA)
  - Closing synthesis (cases mapped on framework)
- Speaker notes are embedded per module above — copy verbatim into notes pane.
```

This section is the explicit handoff to the PPTx skill. Be specific.

---

## Open Questions for Reviewer

```markdown
## Open Questions for Reviewer
- Are the two live cases (Module 3) ones we have permission to discuss publicly, or do we need to anonymise?
- Should the exit ticket be anonymous? Affects how candid the "what did we get wrong" answers will be.
- Is 30 days the right commitment horizon, or does the cohort's review cycle make 60 more realistic?
```

Bullet list of decisions the user / collaborator should make before deck-building. Keeps review structured.
