# Memory

This directory is the skill's persistent memory across sessions. The skill reads these files on **every** invocation and treats them as overrides on the defaults baked into the SKILL.md and references.

Three files / directories live here:

- `user-preferences.md` — persistent preferences about format, voice, required sections, things to avoid.
- `corrections.md` — facts the user has previously corrected. The skill must not repeat these errors.
- `templates/` — user-uploaded outline templates. If a template matches the session type being designed, the skill prefers it over the canonical template in `references/output-template.md`.

## How entries get added

Claude (running the skill) writes to these files when the user signals a correction or a new preference. Triggers and write conventions are defined in SKILL.md under "When the user corrects you or gives a new preference."

The user can edit these files directly at any time. Entries are intentionally plain markdown — readable, editable, diff-friendly.

## Conventions

- Every entry begins with an ISO date: `- 2026-05-31: <entry>`
- Be specific. "Use bullet lists not prose for module beats" beats "format better".
- When a newer entry supersedes an older one, leave both with a note: `(supersedes 2026-04-12 entry)`.
- The user owns this directory. Edits, deletions, reorganisations are all fine.
