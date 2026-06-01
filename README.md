# training-outline-designer

An Anthropic-skill that turns a training/speaking opportunity brief into an instructionally-grounded outline in markdown — structured so a downstream PPTx-generation skill can consume it without further interpretation.

Designed by [Ray Han](https://github.com/) (PhD, Enterprise AI; SAP) for use across executive briefings, technical lectures, hands-on workshops, and keynote talks.

---

## What it does

Given a brief like:

> "60-minute exec briefing at SAPPHIRE on enterprise AI adoption patterns, ~40 CIOs from manufacturing and CPG, mixed AI fluency, in-person, no breakouts, three objectives…"

…the skill produces a single markdown document with:

- A learning-design header (title + one-sentence promise)
- Explicit assumptions (every inferred fact flagged for the reviewer)
- 3–5 Bloom's-calibrated learning objectives
- A session arc that names its instructional framework
- A time budget that sums to the requested duration, with breaks scheduled
- Per-module breakdowns including: outcome, Bloom's level, key beats, active-learning moment, transition, **slide plan** (one line per slide in a parser-friendly grammar), speaker notes, materials
- A `Check for Understanding` block tied to objectives
- A `PPTx Handoff Notes` section (deck length target, visual style, motifs, original-diagram needs)
- `Open Questions for Reviewer` — decisions the author/collaborator should lock before deck-building

The slide plan grammar is strict:

```
- Slide <module>.<index> — <Title> — type: <type> — beats: <semicolon-separated beats> — visual: <generation-ready prompt>
```

Each `visual:` is written as a self-contained prompt covering composition, concrete elements, style, and constraints — not a label.

---

## Install

### As a Cowork skill

Drop `training-outline-designer.skill` (the packaged archive) into Cowork and click **Save skill**. Available in all sessions after that.

### As a Claude Code skill

```bash
git clone https://github.com/<your-username>/training-outline-designer.git ~/.claude/skills/training-outline-designer
```

Claude will discover the skill on the next session start.

### Manually

Copy the `training-outline-designer/` directory into wherever your agent harness reads skills from. The skill is a single SKILL.md plus three reference files and one example.

---

## Use

Just describe an opportunity. The skill triggers on phrases like:

- "Design a session on X"
- "I have a 90-min talk coming up at <event>"
- "Outline for a workshop"
- "Help me design a training on…"
- "I'm speaking at <event> about X"

If your brief is rich, the skill drafts directly. If critical fields are missing (duration, cohort, audience, objectives, format), it batches all the questions into a single message rather than peppering you one at a time, and offers a "just draft it" escape hatch.

---

## Structure

```
training-outline-designer/
├── SKILL.md                       # The skill itself — when to trigger, how to draft
├── README.md                      # This file
├── LICENSE                        # MIT
├── references/
│   ├── frameworks.md              # ADDIE, Bloom's, andragogy, 4MAT, Kolb, Kirkpatrick
│   ├── pacing.md                  # Attention curves, chunking, cognitive load
│   └── output-template.md         # Canonical markdown structure, annotated
├── assets/
│   └── example-outline.md         # A worked example outline
├── memory/                        # Persistent learnings — see "Self-updating" below
│   ├── user-preferences.md        # Persistent format/voice/section preferences
│   ├── corrections.md             # Facts the skill must not get wrong again
│   └── templates/                 # User-uploaded outline templates (preferred over canonical)
└── evals/
    └── evals.json                 # Test cases used during development
```

## Self-updating

The skill reads `memory/` on every invocation and treats it as overrides on the defaults. When you correct the skill or give it a new persistent preference — phrases like *"from now on always include a Pre-work section"*, *"actually X is Y"*, *"use this template"* — it appends to the appropriate memory file and confirms what it wrote.

This means the skill compounds over time: it gets better at matching your voice, your formats, and your domain facts without you having to repeat yourself.

If you've cloned this as a git repo, your `memory/` changes are local edits you can commit (or not) — they don't have to be pushed unless you want them versioned.

---

## How it was built

The skill was developed using Anthropic's `skill-creator` skill with two iteration cycles:

| Iteration | With-skill pass rate | Baseline pass rate | Delta |
|-----------|---------------------|--------------------|-------|
| 1         | 95%                 | 34%                | +0.61 |
| 2         | **100%**            | 34%                | +0.66 |

Across 19 assertions covering three test cases (rich brief, sparse brief that should force batched questions, hands-on workshop with heterogeneous expertise).

The iteration-2 changes were driven by reviewer feedback that the `visual:` field needed to be a generation-ready prompt for downstream agents, not a terse label.

---

## Downstream PPTx handoff

The skill is designed to hand off cleanly to a PPTx-generation skill or agent. The contract:

- Each slide is exactly one line, parseable by the grammar above
- `type` is one of: `title`, `concept`, `diagram`, `data`, `quote`, `activity`, `transition`, `caveat`, `summary`
- `visual:` is a self-contained prompt usable by an image generator or a designer
- Speaker notes per module are tight prose, ready to paste verbatim into PPTx notes panes
- `PPTx Handoff Notes` at the end summarises deck length target, style cues, recurring motifs, and which slides need original diagrams

---

## Frameworks used

The skill chooses among these based on session type:

- **Backwards Design** (Wiggins & McTighe) — always
- **Bloom's Revised Taxonomy** — for objective verb calibration
- **Andragogy** (Knowles) — for adult-learner framing
- **4MAT** (McCarthy) — Why/What/How/What-if arc, especially for mixed-style executive cohorts
- **Kolb's Experiential Cycle** — for hands-on workshops
- **Kirkpatrick Four Levels** — when ROI/post-session impact is in scope

Defaults: Backwards Design + Bloom's + Andragogy.

---

## License

MIT — see [LICENSE](LICENSE).

---

## Contributing

Pull requests welcome. If you've got a session type the skill handles poorly, open an issue with the brief and the outline it produced — those become the next iteration's test cases.
