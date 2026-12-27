# Writing Evergreen Living Specs

Living specs capture the **current baseline truth** of a system. They live at stable, prefix-free paths (default `docs/specs/architecture.md`, or the repository's existing `docs/` convention) so links from `AGENTS.md` and change docs never churn.

For UI-bearing applications, pair this with the `docdd-ui-spec` skill to maintain a dedicated `docs/specs/ui-ux.md` (or `docs/UI_UX_SPEC.md`).

## Architecture & Functional Baseline (`architecture.md`)

Keep this document focused on durable structure and behavior—skip implementation trivia that is easier to read directly in code.

Recommended sections (omit any that do not apply):

- **Positioning & Engineering Principles**: What the system does and the core trade-offs that shape decisions (decoupling boundaries, zero-reinvention rules, performance or security constraints).
- **Repository & Module Boundaries**: Module tree and strict dependency direction rules.
- **Key Dependencies & Alignment Constraints**: Only dependencies whose versions, traits, or compatibility choices matter across modules.
- **Functional & Domain Specifications**: Grouped by capability; specify supported modes, inputs/outputs, invariants, and edge-case contracts.
- **Core Interfaces, Data & Async Models**: Public API seams, error taxonomy, persistence/migration conventions, and concurrency or stale-result protection rules.
- **Verification Strategy**: What is verified at each layer (unit/vector tests, integration tests, manual checks) and where test suites live.

## Keeping Living Specs Healthy

- **Document reality, not aspirations**: In brownfield repos, verify every module path, interface, and behavior against actual code before writing it down.
- **Link from `AGENTS.md`**: Add a one-line pointer in `AGENTS.md` stating when agents must read the spec.
- **Stay concise**: If a section turns into a line-by-line narration of source code, trim it back to contracts and invariants.
