# Designing an In-Flight Change (`design.md`)

Use a change design doc to align with the user on **what will change, what will not change, and what contracts must hold** before editing code.

- Default path: `docs/changes/<change-name>/design.md` (short kebab-case slug, **no date or version prefix** while active).
- In brownfield repos using a flat `docs/` directory, place the active doc where the repo expects it and archive it on completion.

## Recommended Structure

Include only the sections relevant to the change:

1. **Context & Goals**
   - Briefly state the problem being solved and link to the relevant living specs (`architecture.md`, `ui-ux.md`).
2. **Scope & Explicit Non-Goals**
   - List what is in scope and, just as importantly, what is **explicitly out of scope** for this change. Non-goals prevent scope creep and speculative over-engineering by agents.
3. **Domain, Data & Migration Design**
   - New entities, schema changes, storage migrations, backward-compatibility rules, serialization/import-export formats, and failure fallback behavior.
4. **Module & API Contracts**
   - Affected modules, new public signatures or interfaces, error variants, and dependency direction checks.
   - Use concise signatures or tables rather than pasting full implementations.
5. **UI & Interaction Delta** *(if applicable)*
   - Reference the project's living UI spec (see `docdd-ui-spec`) for baseline tokens and restraint guardrails, and describe only what is new or changed: navigation entry points, controls, state transitions, async/loading handling, shortcuts, and i18n keys.
6. **Edge Cases & Verification Plan**
   - Tricky boundary conditions, concurrency/race risks, permission or platform fallbacks, and the concrete behaviors to verify across unit, integration, and manual checks.
7. **Closure Reminder**
   - One short note naming which living specs and `AGENTS.md` sections will need updating once the change ships.

## Anti-Patterns to Avoid

- **No static step-by-step task checklists (`tasks.md`)**: Pre-authoring 30 sequential micro-tasks turns the doc into a brittle harness that goes stale on the first surprise. Let the implementing agent plan and adapt execution dynamically against the contracts in `design.md`.
- **No implementation dumps**: Do not write full function bodies in Markdown; specify types, invariants, and behavioral contracts instead.
- **No silent contradictions**: If the change intentionally alters a rule in `docs/specs/`, call that delta out explicitly so reviewers see it before implementation.
- **No premature coding**: Present the completed `design.md` for user review and approval before starting implementation unless the user explicitly asks to proceed immediately.
