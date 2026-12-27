---
name: docdd
description: >-
  Thin Document-Driven Development (DocDD) workflow for AI coding agents. Use
  when creating or auditing AGENTS.md or repo docs, designing a non-trivial
  feature or refactor in a design.md before coding, syncing docs back to
  architecture specs after shipping, archiving completed design docs, or
  cleaning up stale or contradictory docs. Skip for trivial fixes, typos, or
  throwaway scripts.
license: MIT
metadata:
  author: entr0pia
  version: "2026.4.0"
---

# DocDD — Thin Document-Driven Development

DocDD uses concise, living Markdown as an external memory and alignment layer for AI coding agents. It optimizes for capable modern models: capture **intent, boundaries, invariants, and non-obvious gotchas**, skip bureaucratic micromanagement, and keep documentation synchronized with reality so context stays sharp.

## Core Principles

1. **Thin docs over heavy harnesses**: Document what a model cannot deduce from general knowledge—product goals, explicit non-goals, dependency boundaries, domain contracts, and repo-specific traps. Do not pre-author static step-by-step task checklists; let the implementing agent plan execution dynamically.
2. **Text is cheaper than code**: For non-trivial features or architectural changes, align on a short design doc before writing code. Catching flawed boundaries in Markdown costs minutes; rewriting tangled code costs hours.
3. **Living truth, zero context rot**: Separate evergreen specifications from in-flight changes. Once a change ships, fold durable rules back into living specs and `AGENTS.md`, archive the change doc with a date prefix, and delete contradicted or obsolete prose.
4. **Keep `README.md` user-facing**: In AI-assisted repositories, `README.md` is for end users—what the project does, installation, usage, and license. Keep internal directory trees, module maps, architecture details, and dev/test workflows in `AGENTS.md` and `docs/specs/` instead of cluttering `README.md`.
5. **Stay scoped to documentation**: DocDD handles soft alignment and project memory. Hard verification—tests, type checks, linters, or TDD—belongs to the repository's existing toolchain or dedicated testing skills. Visual aesthetics belong to the project's chosen design system or dedicated UI design skills.
6. **Know when to skip ceremony**: Do not write a design doc for typos, trivial one-file fixes, dependency bumps, or throwaway scripts.

## Repository Layout

Choose the layout that fits the repository's history:

### Structured Layout (Default for Greenfield & Multi-Spec Repos)

```text
repo/
├── AGENTS.md                              # Onboarding map, exact commands, invariants, gotchas
└── docs/
    ├── specs/                             # Evergreen source of truth (no date or version prefix)
    │   ├── architecture.md                # Baseline architecture, domain contracts, verification
    │   └── ui-ux.md                       # Optional: project UI tokens & interaction contracts
    └── changes/
        ├── <change-name>/                 # Active change (no date prefix while in flight)
        │   └── design.md
        └── archive/
            └── YYYY-MM-DD-<change-name>/  # Archived after folding durable truths back
```

### Brownfield Adaptation (Existing `docs/` Layout)

If a mature repository already maintains documentation in a flatter layout—such as `docs/UI_UX_SPEC.md`, `docs/screenshots/`, and `docs/archive/YYYY-MM-DD-<NAME>.md`—preserve that structure and document it clearly in `AGENTS.md` rather than moving existing files around.

## Workflow Phases

Read only the reference guide needed for the current phase:

### 1. Bootstrap or Audit `AGENTS.md`
When setting up a repository for agent work, onboarding onto an undocumented codebase, or fixing stale agent instructions:
- Read [references/agents-md.md](references/agents-md.md).
- Inspect the actual codebase, build files, CI workflows, and recent git history first—never invent commands or module paths.
- Keep `AGENTS.md` focused on repository map, runnable commands, non-obvious invariants, gotchas, and pointers into `docs/`.

### 2. Establish or Update Living Specs
When capturing long-lived system architecture, module boundaries, or domain contracts:
- Read [references/living-specs.md](references/living-specs.md).
- Keep paths stable and prefix-free (`docs/specs/architecture.md`; for UI-bearing apps, pair with `docdd-ui-spec` for `docs/specs/ui-ux.md`).
- Link every evergreen spec from `AGENTS.md` with a clear trigger telling agents when to read it.

### 3. Design a Non-Trivial Change Before Coding
When planning a new feature, cross-module refactor, schema migration, or new public contract:
- Read [references/change-design.md](references/change-design.md).
- Inspect existing specs and affected code first so the design builds on current truth.
- Create `docs/changes/<change-name>/design.md` (or follow the repo's established active-doc convention).
- Focus on scope, explicit non-goals, data/API/UI contracts, edge cases, and verification boundaries. Pause for user review before implementation.

### 4. Fold Back, Archive, and Prune
When a planned change is implemented and verified, or when docs have drifted behind code:
- Read [references/archive-hygiene.md](references/archive-hygiene.md).
- Promote durable behavior, new invariants, and newly discovered gotchas into living specs and `AGENTS.md`.
- Move the completed change doc into `archive/` with a `YYYY-MM-DD-` completion prefix and update all affected relative links.
- Remove stale statements, resolved workarounds, and contradictory descriptions.

## Hard Guardrails

- **Verify against code, never guess**: Every file path, command, flag, and type name in documentation must match the real repository.
- **No static execution checklists in design docs**: Define *what must hold true* and *how to verify it*, not a brittle list of micro-steps.
- **No personal or machine-specific paths**: Never write absolute user-directory paths or secrets into tracked docs.
- **Keep links intact**: Whenever a document is moved or archived, search the repository for references to its old path and fix relative links immediately.
