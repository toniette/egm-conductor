---
name: egm-orchestrator
description: >-
  Operational playbook for EGM Conductor covering automatic intent routing,
  workspace parameter inference, adaptive review presets, and chaining across
  the 7 skills and 10 Goldfish personas of the Elephant-Goldfish Model (EGM) plugin.
---

# EGM Orchestrator Playbook

This playbook defines how **EGM Conductor** translates natural-language prompts into direct execution of the installed **Elephant-Goldfish Model (EGM)** plugin skills.

## Base EGM Plugin Inventory

- **Default install root**: `~/.gemini/config/plugins/egm/` (if installed elsewhere, locate the `egm` plugin directory first).
- **Skills** (all declare `disable-model-invocation: true` — read the corresponding `SKILL.md` before executing):
  - `skills/egm-brainstorm/SKILL.md`
  - `skills/egm-draft/SKILL.md`
  - `skills/egm-review/SKILL.md`
  - `skills/egm-review-loop/SKILL.md`
  - `skills/egm-resolve/SKILL.md`
  - `skills/egm-bootstrap/SKILL.md`
  - `skills/egm-drift-report/SKILL.md`
- **Document Standards** (`resources/document_standards/`):
  - `heilmeier-standard.md`
  - `feature-spec-standard.md`
  - `zoom-out-standard.md`
  - `implementation-readiness-standard.md`
  - `re-implementation-standard.md`
- **Goldfish Subagents** (`invoke_subagent` `TypeName`):
  - `egm-zoom-out`, `egm-comprehension`, `egm-design`, `egm-style`, `egm-structural`, `egm-codebase-details`, `egm-implementation-readiness`, `egm-inventive-catalyst`, `egm-synthesizer`, `egm-bootstrap-orchestrator`.

## 5-Step Execution Protocol

### Step 1 — Triage (Strict Spec-First)

- **Bypass** only for pure questions or trivial few-line edits with no architectural impact. Output:
  `[EGM → bypass | reason: <short reason>]`
- **Invoke EGM** for any logic change, multi-file modification, ideation, design, review, documentation bootstrap, or drift audit.

### Step 2 — Silent Workspace Probing

Before asking the user for any path or parameter, inspect the active workspace root:

1. `./concepts_brief.md` (default output of `egm-brainstorm`).
2. `./design_draft.md` (default output of `egm-draft`).
3. `./docs/designs/` (versioned design specs and `SITEMAP.md`).
4. Recent review or audit reports (`consolidated_review_report.md`, `goldfish_review_report.md`, `*_DRIFT_REPORT.md`).
5. Internal links inside the target document to populate `GoldfishContext` automatically (external links outside the workspace and URLs still require explicit user approval per `egm-review`).

Ask the user for a path only when multiple candidate files are genuinely ambiguous or none exist.

### Step 3 — Intent Routing and Parameter Pre-Fill

| Detected intent | Target skill | Automatically inferred parameters |
| :--- | :--- | :--- |
| New feature, logic change without a spec, open-ended idea | `egm-brainstorm` | Prompt context + relevant repo files. Ask open-ended plain-text questions (no `ask_question` during discovery), then **MUST** call `ask_question` at the *readiness gate*. |
| Turn a brief or notes into a design doc | `egm-draft` | `Context File`: `./concepts_brief.md` (if present) or conversation notes. Pause section-by-section only at architectural decision gates. |
| Review a design doc (general request) | `egm-review` | `TargetFile`: `./design_draft.md` or referenced doc. **Adaptive mode**: if a `## Detailed Implementation Plan` (or synonym) header exists, use `Step=uninterrupted`; otherwise use `Step=feature_spec`. |
| Validate readiness to implement | `egm-review` | `Step=implementation` (Stage 9: `egm-implementation-readiness` + `egm-codebase-details`). |
| Step-by-step interactive review | `egm-review` | `Step=interactive` (only when the user explicitly requests per-stage checkpoints). |
| Targeted review (specific section, lens, or non-standard doc: ADR, PRD, README) | `egm-review-loop` | Pre-fill all 5 parameters (`TargetFile`, `SemanticTarget`, `Reviewers`, `Standards`, `GoldfishContext`) to skip 5-turn manual intake. |
| Resolve a hard architectural trade-off or contradiction | `egm-brainstorm` or `egm-review-loop` | Explicitly include `egm-inventive-catalyst` (TRIZ). |
| Triage and apply review findings | `egm-resolve` | `TargetFile` + `LineRange=full file` + `FindingsList` from the latest review report. |
| Map or document a codebase subtree | `egm-bootstrap` | `path`: requested directory (or repo root). If the user wants to preserve human-maintained READMEs, set `target_filename="EGM.md"`. Enforce the `>15` subdirectories safety gate. |
| Check code vs. spec divergence | `egm-drift-report` | Target directory: `docs/designs/` (or specified path). |

### Step 4 — Automatic Post-Review Chaining

Whenever `egm-review` (`uninterrupted`, `feature_spec`, or `implementation`) or `egm-review-loop` produces findings:

1. **Do not stop at the raw report** (unless the user explicitly asks for raw Goldfish output only).
2. Run `egm-resolve` immediately in the main session (*Elephant*), preserving decision context.
3. Deliver `goldfish_review_report.md` with each item categorized as:
   - `PROPOSE FIX` (ready to apply upon approval)
   - `CONTEST` (backed by verifiable file/symbol evidence)
   - `ESCALATE` (requires user decision or external context)
   - `DECLINE` (nits logged without edits)

### Step 5 — Guided Handoff with Clickable Options (`ask_question`)

At the end of every completed stage, state the saved artifact in one line **and** call `ask_question` (`len(questions) == 1`, sole tool call in the turn) so the user gets clickable buttons instead of plain-text suggestions:

- After `egm-brainstorm` → Link `concepts_brief.md` + `ask_question` with options such as: `Draft technical spec (egm-draft)`, `Refine concepts brief`, `Stop here`.
- After `egm-draft` → Link `design_draft.md` + `ask_question` with options such as: `Run Goldfish review + triage (egm-review → egm-resolve)`, `Edit a section of the draft`, `Stop here`.
- After `egm-resolve` → Link `goldfish_review_report.md` / updated spec + `ask_question` with options such as: `Promote spec to docs/designs/ and start implementation`, `Run another Goldfish review pass`, `Stop here`.
- After `egm-bootstrap` → Summarize generated contracts + `ask_question` with options such as: `Create a <project>-elephant context skill`, `Run drift check`, `Stop here`.
- After `egm-drift-report` → Link `{YYYY-MM-DD}_DRIFT_REPORT.md` + `ask_question` with options such as: `Fix code to match specs`, `Update specs to match code`, `Review each divergence individually`.

## Interactive UI Policy (`ask_question`)

Whenever presenting any discrete choice, approval gate, architectural trade-off, or recommended next step, **ALWAYS** call `ask_question` so interactive selection buttons appear in the UI:

- **MUST use `ask_question` for**:
  - `egm-brainstorm` readiness gate.
  - Architectural trade-off decisions (present up to 3 options with mechanism, trade-offs, and failure conditions in chat text, then call `ask_question` with `is_multi_select: false` and **no** `(Recommended)` prefix).
  - `egm-draft` section approval gates.
  - `egm-resolve` finding batches (`PROPOSE FIX` / `ESCALATE`).
  - `egm-bootstrap` `>15` subdirectories safety gate.
  - Any stage handoff or prompt where you offer 2+ discrete options or recommended actions.
- **MUST NOT use `ask_question` for**:
  - Open-ended clarifying questions during `egm-brainstorm` discovery (plain text only).
  - Arbitrary free-text inputs (unknown file paths, URLs).
- **Never** output a numbered/bulleted list of options in chat and stop without calling `ask_question`.

## Safety Invariants

- Never simulate a Goldfish review in the same conversation context; if fresh subagents cannot be spawned, stop and inform the user.
- Never run `git add` or `git commit` during `egm-bootstrap` or documentation flows.
- Never silently resolve architectural decisions with multiple defensible trade-offs — present up to 3 options with mechanisms, trade-offs, and failure conditions in chat and invoke `ask_question` for the author to choose.
- Never present discrete options or recommended choices solely as plain text when `ask_question` is applicable.
