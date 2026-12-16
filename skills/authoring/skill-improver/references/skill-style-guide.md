# LLM-first Skill Style Guide

Use this guide when creating or refactoring skills in this repo. A skill is a **runtime instruction contract for an LLM**, not human-facing documentation: it tells the model when to activate, what rules are non-negotiable, how to decide, what to do, and what to return.

## Required Structure

Every `SKILL.md` MUST use this order unless a section is truly irrelevant:

1. **Frontmatter** — complete metadata for skill discovery.
2. **Activation Contract** — exact situations that load the skill.
3. **Hard Rules** — constraints the LLM MUST NOT violate.
4. **Decision Gates** — short tables or bullets for branching choices.
5. **Execution Steps** — ordered operational workflow.
6. **Output Contract** — required final format or artifacts.
7. **References** — local files only; supporting detail lives outside the skill.

`## Compact Rules` is not required. Agents load the full `SKILL.md` as the source of truth; do not inject generated summaries.

## Frontmatter Rules

- `description` MUST be one physical line, YAML-safe, and quoted.
- Put trigger words first: `"Trigger: ... . {What the skill does}."`
- `description` SHOULD be <=160 chars and MUST be <=250 chars.
- Include complete `name`, `description`, `license`, `metadata.author`, and `metadata.version`.
- Do NOT add a `Keywords` section; discovery uses frontmatter.

## Body Budget

- Target **180–450 tokens** for the skill body.
- Recommended maximum: **700 tokens**.
- Hard maximum: **1000 tokens**. Move examples, schemas, and background into `assets/` or `references/`.

## Writing Rules

### DO

- Write imperative runtime instructions: “Load X”, “Check Y”, “Return Z”.
- Lead with the activation trigger and hard constraints.
- Use compact tables for decision gates.
- Keep examples minimal and executable.
- Link to local supporting files for details.

### DON'T

- Explain history, motivation, or tutorial background.
- Duplicate long docs inside the skill.
- Add generic advice the LLM cannot execute.
- Use external URLs as primary references.
- Hide critical rules below examples.

## Supporting Files

- Use `assets/` for templates, schemas, fixtures, generated examples, or validators.
- Use `references/` for local docs that explain concepts or edge cases.
- Keep references stable and relative to the skill directory when possible.

## Output Validation

Adopt a validator script when all three conditions hold:

1. The output has objectively checkable structure (frontmatter, required sections, counters, enums) — not semantic judgment.
2. A costly action or persisted artifact benefits from the gate (commit, PR, generated `.md` parsed by another skill).
3. The skill enforces it: a hard rule plus an execution step that runs the script and fixes `ERROR:` until exit 0.

Do NOT validate meaning with regex: a validator may prove a section exists, never that its content is sound. Skip validators for conversational or judgment outputs.

Convention:

- Location: `assets/validate_{artifact}.py`, referenced in `References`.
- Contract: exit 0 and print `OK` when valid, else exit 1 with one parseable `ERROR:` line per problem; `WARNING:` lines never change the exit code.
- Header docstring lists usage, exit codes, and error codes.
- Skills with a validator: `adr`, `module-design`, `create-commit`, `create-pr`, `github-define-issue`, `github-planner`, `github-triage`, `bug-scan`, `mutation-test`, `api-security-scan`, `tech-debt-scan`, `performance-scan`, `code-review-bot`, `skill-creator`, `skill-improver`, `mentor`.

## Skill Discovery

- Skills live under the harness's skills directory (for example `.github/skills/`, `.opencode/skills/`, or `.claude/skills/`), or under `skills/{category}/` in this repo; each skill is one directory containing a `SKILL.md`.
- Discover skills by scanning those directories for `*/SKILL.md` and `*/*/SKILL.md` (flat and one-category layouts). This repo has no generated skill registry.
- Delegators pass exact `SKILL.md` paths to subagents, and subagents read the full skill before work.
- Use `skill-improver` to audit and refactor existing skills against this guide.

## Quality Gates

- Frontmatter is complete, quoted, single-line, and trigger-preserving.
- Required sections exist in the expected order.
- Hard rules are testable or observable.
- Decision gates cover meaningful forks only.
- Output contract tells the LLM exactly what to return.
- References point to local files.
- If the output is structured, a validator exists and the skill runs it before finishing.

## Refactor Checklist

- [ ] Move explanatory prose to local references.
- [ ] Collapse repeated rules into one hard rule.
- [ ] Replace prose branches with a decision table.
- [ ] Trim examples to the smallest useful case.
- [ ] Recheck description length and trigger words.
