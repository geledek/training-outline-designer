# Templates

User-uploaded outline templates. The skill prefers a template here over the canonical structure in `references/output-template.md` when the session type matches.

## Naming convention

Name files by session type, lowercase, kebab-case:

- `executive-briefing.md`
- `keynote.md`
- `hands-on-workshop.md`
- `university-lecture.md`
- `multi-day-bootcamp.md`

The skill matches on the closest filename to the session type it's drafting. If multiple could match, it asks the user once.

## Format

Each template is a markdown skeleton with placeholders. The skill fills the placeholders during drafting. Templates should preserve the canonical section names (Brief, Learning Objectives, Time Budget, Modules, etc.) so the PPTx handoff still parses — but can add user-specific sections (pre-work, post-session follow-up, sponsor acknowledgements, etc.) and reorder where it makes sense.
