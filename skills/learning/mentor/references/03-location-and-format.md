# 03 — Location & Formats

## Resolving the base

Both `mentor` and `learning-profile` share one base directory so they read the same files.

1. If `LEARNING_HOME` is set and non-empty, use it (escape hatch to share one profile across
   platforms).
2. Else derive the harness config base from the loaded skill's own path. A skill lives at
   `<base>/skills/<name>/SKILL.md`, so the base is the grandparent of the skill directory.
   Examples: OpenCode `~/.config/opencode`, Claude Code `~/.claude`, Codex `~/.codex`.
3. If neither is available, ask the learner for the path via the option prompt. Never guess and
   never write outside the resolved base.

## Layout

```
{base}/learning/
├── profile.md                     # owned by learning-profile
├── evidence/
│   └── {YYYY-MM}.jsonl            # append-only, written by mentor
└── sessions/
    ├── {YYYY-MM-DD}-{slug}.md     # plan and record, from assets/session-plan-template.md
    └── {YYYY-MM-DD}-{slug}.html   # self-contained interactive lesson, from assets/visual-lesson-template.html
```

Create `evidence/` and `sessions/` when you first write to them.

## Reading the profile

`mentor` reads `profile.md` frontmatter (`version`, `evidence_cursor`) and body but never writes
it. If it is absent, load `learning-profile` to create it before designing anything.

## Evidence event (one JSON object per line)

```json
{
  "id": "2026-10-03T14:05:00Z-01",
  "ts": "2026-10-03T14:05:00Z",
  "session": "2026-10-03-react-hooks",
  "domain": "react",
  "signal": "gap",
  "observation": "confused by dependency arrays after cleanup",
  "confidence": 0.7,
  "evidence": "took 3 attempts; asked why cleanup reruns"
}
```

Append only; never edit, reorder, or delete a line. `learning-profile` owns the cursor that
tracks which events it has folded.

## Session files

Each session uses one slug and two files under `sessions/`:

- `{YYYY-MM-DD}-{slug}.md` — plan before delivery, record after; update its `status` and Record
  section after delivery.
- `{YYYY-MM-DD}-{slug}.html` — the learner-facing visual lesson. It must be self-contained,
  work offline, pass `assets/validate_visual_lesson.py`, and follow `references/04-visual-lessons.md`.
  Re-run the validator after any edit or regeneration.
