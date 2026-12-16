# 04 — Visual Lessons

Every `mentor` session is delivered through a single self-contained, interactive HTML lesson.
The `.md` file is the plan and record; the `.html` file is what the learner actually uses.

## Non-negotiable artifact contract

- One file per session: `{base}/learning/sessions/{YYYY-MM-DD}-{slug}.html`, matching the
  `.md` session slug.
- Starts from `assets/visual-lesson-template.html` and keeps its structural hooks:
  `body[data-modality]`, `data-step` sections (3+), `data-quiz` assessment, a second interaction
  (`data-toggle` or `<details>`), `[data-progress]`, an inline `<svg>` or `[data-visual]`,
  `<main>`, `<h1>`, `aria-live` feedback, `prefers-reduced-motion`, and a `[data-download]`
  section with the modality-matched `[data-download-item]` entry/entries.
- Self-contained and offline: inline CSS, JS, and SVG only. No CDNs, remote fonts, remote
  images, iframes, analytics, or network calls. The learner opens it by double-click.
- Accessible: `lang` set to the learner's language, keyboard-operable controls, visible focus,
  strong contrast, colour never the only signal, responsive layout, print styles intact.
- Localize all visible text to the language in the profile's constraints (ask if unknown).
- Validate before delivery and fix every `ERROR:`:
  `python3 assets/validate_visual_lesson.py --file <lesson.html>` → `OK`.

## Audience: assume a non-technical learner

- Write like a friendly guide, not documentation: short sentences, active voice, one idea per
  block. Explain or replace jargon; use everyday analogies before formal terms.
- Never ask the learner to install anything, run a terminal command, start a server, or read
  raw code unless the subject itself is code.
- Give the exact file path and a plain instruction: "Open this file in your browser (double-click,
  or right-click → Open with → your browser)." Offer to open it for them if the environment
  supports it, but keep the path visible.
- Buttons say what happens ("Show a hint", "Check my answer"), not "Submit" or "Run".
- The lesson must remain useful if a learner only scrolls: do not hide core content behind
  interactions. Interactions reveal hints, practice, or feedback.

## Downloadable version by modality

Every lesson includes a final step (`[data-download]`) with a downloadable version matched to
the profile modality. Declare the modality on `<body data-modality="...">` using the profile
enum (`visual`, `auditory`, `reading/writing`, `kinesthetic`, `mixed`). Keep **only** the
matching download item(s); the validator rejects mismatches.

| Modality          | Required download item(s)                        | Filename example                 |
| ----------------- | ------------------------------------------------ | -------------------------------- |
| `visual`          | `data-download-format="svg"`: inline summary SVG | `01-tema-esquema.svg`            |
| `reading/writing` | `data-download-format="print"`: one-page summary | `01-tema-resumen.pdf` (printed)  |
| `auditory`        | `data-download-format="txt"`: narration script   | `01-tema-guion.txt`              |
| `kinesthetic`     | `data-download-format="print"`: practice sheet   | `01-tema-practica.pdf` (printed) |
| `mixed`           | both `svg` and `print` (summary)                 | two files                        |

- **SVG:** embed the visual summary inside the download item and give the button
  `data-download-svg` plus `data-filename`. No external image or library.
- **TXT:** put the narration script in a visible `[data-download-text]` preview (a `<pre>` is
  fine) and give the button `data-download-txt` plus `data-filename`.
- **Print/PDF:** put the condensed content in `.print-sheet` and give the button `data-print`.
  Clicking it clones the sheet into `#print-area` and opens the browser print dialog; the
  learner chooses "Save as PDF". Never add external PDF libraries or require a server.
- Do not leave items for other modalities in the generated lesson. If the profile modality is
  missing, ask before choosing (use `mixed` only if the learner confirms it).
- The summary is condensed, not the whole lesson: diagram labels for visual learners; key
  ideas, vocabulary, example, and self-check for reading/writing; worksheet/checklist with a
  short exercise for kinesthetic; pause markers and questions for auditory.

## Visual grammar

- Each step has one obvious visual anchor: diagram, flow, before/after, comparison table,
  timeline, annotated example, or simple metaphor. Prefer inline SVG and CSS cards over prose.
- Show the whole before the parts: an overview map or numbered flow first, then detail.
- Use progressive disclosure for hints and explanations, not for the only copy of a concept.
- Keep visual text short (labels, 2–4 words); put explanation in body text or captions.
- Use a calm palette with one accent colour, generous spacing, and 17–20px body text.
- Diagrams that carry meaning get `role="img"` and an `aria-label` (or a `<figcaption>`).

## Interaction patterns (pick what fits the objective)

| Pattern                | Use for                   | Implementation hint                                   |
| ---------------------- | ------------------------- | ----------------------------------------------------- |
| Predict then reveal    | misconceptions, hooks     | `data-toggle` button + hidden `.reveal-body`          |
| Show me / hide me      | annotated examples, hints | `<details>` or `data-toggle`                          |
| Instant-feedback quiz  | success criteria, checks  | `data-quiz` form, `data-correct`, `aria-live` output  |
| Before / after toggle  | contrast concepts         | two buttons or a checkbox switching visible panels    |
| Sort or match by click | vocabulary, categories    | buttons from a word bank into labelled buckets        |
| Self-check checklist   | end-of-session criteria   | checkboxes mapped to the objective's success criteria |
| Reflection notes       | consolidation, evidence   | labelled `<textarea>` (optional local autosave)       |

Avoid drag-and-drop as the only interaction (poor keyboard/touch support), timed pressure, and
decorative animation. If the profile asks for delayed feedback, frame checks as "try first, then
reveal the explanation" instead of immediate auto-grading.

## Structure mapped to the session plan

1. **Hook / warm-up** — a question, surprising visual, or quick prediction.
2. **Big picture** — the visual model, diagram, or flow for the objective.
3. **Worked example / input** — walk through one concrete case with a reveal or `<details>`.
4. **Guided practice** — an interactive check with instant feedback, hints, and retry.
5. **Independent check & recap** — self-check against success criteria, reflection prompt,
   summary, and next step.
6. **Downloadable version** — the modality-matched SVG, printable summary/worksheet, or
   narration script, with plain download/print instructions.

Reorder the middle steps to honour the profile's structure preference (examples-first vs
theory-first); keep the hook, practice, and recap.

## Adapting to the profile

- **Pacing:** fast → fewer words, optional reveals skippable; deliberate → more hints, smaller
  chunks, more checks, explicit "why it matters" notes.
- **Modality:** visual and mixed learners get diagrams and annotations; kinesthetic learners get
  click/sort/build interactions; auditory learners get clear narration prompts or optional
  read-aloud instructions (still no external audio dependency).
- **Feedback:** gentle → encouraging feedback copy; direct → crisp, factual feedback copy;
  immediate → quiz feedback on submit; delayed → reveal full explanation after the attempt.
- **Session length:** one step ≈ one short block; split long sessions into clearly numbered
  parts and tell the learner where to pause.
- **Constraints:** never violate a `[confirmed]` constraint (language, accessibility, tools,
  schedule). If a constraint makes a browser lesson unusable, surface it and ask before choosing
  a printable or alternative format; keep print CSS working.

## Delivery loop

1. Build the `.md` plan first (objective, success criteria, plan, assessment).
2. Draft the HTML from the template; replace every `{{TOKEN}}`; add 1–3 quiz checks if the
   objective has several success criteria; keep only the download item(s) for the profile
   modality and set `body[data-modality]` to that enum value.
3. Run `validate_visual_lesson.py`; fix `ERROR:` lines until it prints `OK`.
4. Give the learner the path with non-technical instructions; guide them step by step in chat,
   asking them to try the checks and report what happened.
5. Never invent interaction results or quiz outcomes: log evidence only from what the learner
   reports or demonstrates, then record the session `.md` and append evidence events.
6. If adapting mid-session, regenerate or edit the HTML, re-run the validator, and tell the
   learner to refresh the file.
