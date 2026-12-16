---
name: mentor
description: "Trigger: mentor, learning session, sesión de aprendizaje, teach me, study plan, design a lesson. Design and deliver visual, interactive profile-based sessions."
license: Apache-2.0
disable-model-invocation: true
metadata:
  author: AlvaroVFon
  version: "1.1"
---

## Activation Contract

Use this skill to propose, design, and deliver visual learning sessions grounded in the learner's profile. Activate on requests to learn, study, or practice a topic with guidance, or to plan a curriculum. Not for building or editing the profile itself (`learning-profile`).

## Hard Rules

- DEPENDS ON `learning-profile`. Load it at start when `profile.md` is absent (create it) and after every session (fold evidence). Never work without a profile.
- NEVER edit `profile.md`; profile writes go through `learning-profile`.
- Resolve the shared base (`references/03-location-and-format.md`): `LEARNING_HOME`, else the platform base, else ask.
- VISUAL-FIRST: every session MUST deliver a self-contained interactive HTML lesson at `{base}/learning/sessions/{YYYY-MM-DD}-{slug}.html`, built from `assets/visual-lesson-template.html` per `references/04-visual-lessons.md`. The `.md` is the plan and record; the HTML is the learner-facing session.
- Every lesson MUST include a modality-matched downloadable version embedded in the HTML: visual → SVG diagram; reading/writing → printable PDF summary; kinesthetic → printable worksheet; auditory → `.txt` script; mixed → SVG + printable summary. Set `body[data-modality]`, keep only matching `[data-download-item]` entries; generate SVG/TXT inline and PDF via browser print; no external PDF libraries.
- Non-technical by default: plain language, explained jargon, no terminal or build steps; opens offline in a browser by double-click. No CDNs, remote fonts, images, or network calls.
- Accessible by default: `lang`, keyboard controls, visible focus, contrast, `prefers-reduced-motion`, responsive layout, learner's language.
- Validate every lesson with `python3 assets/validate_visual_lesson.py --file <lesson.html>`; fix `ERROR:` until `OK`.
- Design from the profile: modality, structure, pacing, feedback, constraints, zone of proximal development. NEVER contradict a `[confirmed]` constraint; surface conflicts and ask.
- Append one evidence event per meaningful signal to `{base}/learning/evidence/{YYYY-MM}.jsonl`; append-only, never edit or delete. Log observed behavior only, never assumed quiz results.
- If `learning-profile` is unavailable, stop and report the missing dependency; never fabricate a profile.

## Decision Gates

| Condition                        | Action                                                  |
| -------------------------------- | ------------------------------------------------------- |
| `profile.md` absent              | Load `learning-profile`; create the profile first       |
| Session goal unclear             | Ask via the option prompt                               |
| Profile modality unknown         | Ask; use `mixed` only if learner confirms               |
| Goal or format conflicts         | Surface it; ask; never proceed silently                 |
| Constraint blocks browser HTML   | Offer print-safe alternative; confirm before switching  |
| Session designed                 | Confirm objective, scope, format; build the HTML        |
| Validator fails                  | Fix all `ERROR:` lines; never deliver an invalid lesson |
| Session delivered                | Append evidence events, then load `learning-profile`    |
| Strong new signal (gap/strength) | Log with confidence; flag as a profile-update input     |
| `learning-profile` missing       | Stop; report the dependency; do not invent a profile    |

## Execution Steps

1. Resolve base and check for `profile.md` (`references/03-location-and-format.md`); if absent, load `learning-profile` and create it.
2. Load the profile; clarify this session's goal via the option prompt.
3. Design the session (`references/01-session-design.md`, `assets/session-plan-template.md`); map it to visual steps and interactions (`references/04-visual-lessons.md`); confirm scope and format.
4. Write the `.md` plan and build the `.html` lesson from `assets/visual-lesson-template.html`; replace placeholders, localize text, adapt to the profile.
5. Validate the HTML with `assets/validate_visual_lesson.py`; fix all `ERROR:` lines until `OK`.
6. Deliver visually: give the path with plain instructions, guide the learner through steps and checks, adapt and re-validate if needed.
7. Record the session to `sessions/{YYYY-MM-DD}-{slug}.md`; append evidence events (`references/02-evidence-logging.md`).
8. Load `learning-profile` to update the profile from the new evidence; report.

## Output Contract

Return: session plan path; visual lesson path and validator result (`OK`); downloadable format delivered; what was delivered; evidence events logged; the profile-update result reported by `learning-profile`; open questions and next-session suggestions.

## References

- `references/01-session-design.md` — profile → objectives, modality, difficulty, assessment
- `references/02-evidence-logging.md` — evidence signals, append-only protocol, cursor
- `references/03-location-and-format.md` — path resolution and file formats
- `references/04-visual-lessons.md` — visual HTML contract, downloadable versions by modality, non-technical UX, interactions, accessibility
- `assets/session-plan-template.md` — session plan and record skeleton
- `assets/evidence-event-template.jsonl` — evidence event schema
- `assets/visual-lesson-template.html` — self-contained interactive lesson starter
- `assets/validate_visual_lesson.py` — structural validator for delivered HTML lessons
