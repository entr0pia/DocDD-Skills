# Authoring a Lean `AGENTS.md`

`AGENTS.md` is the entry map an agent reads at the start of a session. Aim for roughly 80–220 lines—dense enough to prevent costly mistakes, short enough to stay sharp in context.

Keep technical structure here rather than in `README.md`: repository directory trees, module boundaries, internal build/test commands, and engineering invariants belong in `AGENTS.md` and `docs/specs/`, leaving `README.md` purely for end users.

## What Belongs in `AGENTS.md`

Include only sections that genuinely carry repo-specific signal:

1. **Project Overview & Module Map**
   - Two to four sentences describing what the project is, its primary stack, and its top-level module split.
   - Compact directory tree showing where each responsibility lives.
   - Explicit dependency direction rules when strict layering exists (for example, core library must never depend on UI or platform frameworks).
2. **Executable Setup, Build, Test & Lint Commands**
   - Copy-pasteable commands verified against the repo's build files and CI config.
   - Include fast scoped test commands alongside full-suite commands so agents can iterate cheaply.
   - Note platform-specific invocations, default build flavors, or required runtime versions (for example, specific JDK/Node/Rust versions or Windows vs Unix wrappers).
3. **Architecture & Domain Invariants**
   - Rules the model cannot infer just by glancing at one file: threading constraints, security/memory boundaries, serialization formats, state transitions, test isolation hooks, or dependency version alignment.
4. **Gotchas & Guardrails**
   - Hard-won traps discovered in real debugging (build plugin ordering, symbol stripping bugs, rate-limit fallbacks, forbidden patterns, git/secret safety rules).
5. **Documentation Map**
   - Explicit links to evergreen specs (such as `docs/specs/architecture.md` and `docs/specs/ui-ux.md`) and a brief summary of the repo's change/archive workflow, stating *when* an agent must read each spec.
6. **Pre-Completion Verification Gates**
   - The exact checks expected before finishing a change (formatter, linter, test suite, CI parity).

## What to Leave Out

- **Generic language tutorials**: Do not explain standard Git, Rust, TypeScript, or Kotlin idioms a frontier model already knows.
- **Full feature specifications**: Push deep domain specs, schemas, and UI token tables into `docs/specs/` and link to them.
- **Historical changelogs or temporary task status**: Keep `AGENTS.md` focused on current operational truth.
- **Machine-specific paths or credentials**: Use relative paths or environment variables.

## Auditing an Existing `AGENTS.md`

When auditing a brownfield repo's `AGENTS.md`:
- Compare listed directories and file names against the live tree; remove deleted paths and add newly introduced top-level modules.
- Reconcile build/test/lint commands with `.github/workflows/` or equivalent CI files.
- Check whether recent bug fixes or PRs uncovered gotchas that should be promoted into invariants.
- Trim prose that repeats what is already obvious from a filename.
