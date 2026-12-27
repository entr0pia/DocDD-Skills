# Folding Back, Archiving & Anti-Context-Rot Hygiene

Shipping code is only half the DocDD loop. Leaving completed design docs in active directories—or leaving living specs behind the codebase—creates **context rot**, where conflicting docs silently mislead future agent sessions.

Run this closure pass once a change is implemented and verified.

## 1. Fold Durable Truths Back into Living Docs

Review the shipped implementation against the change's `design.md` and decide where each piece of knowledge belongs:

| Knowledge Type | Destination |
| :--- | :--- |
| Permanent architecture, capabilities, data/API contracts, error models | `docs/specs/architecture.md` (or repo's baseline spec) |
| Permanent UI patterns, tokens, shortcuts, interaction contracts | `docs/specs/ui-ux.md` (or repo's UI spec) |
| New modules, build/test commands, invariants, platform/toolchain gotchas | `AGENTS.md` |
| User-facing features, install/usage changes, or supported capabilities (never internal directory trees or technical internals) | `README.md` (if applicable) |
| Historical rationale, rejected alternatives, one-time migration steps | Leave in the archived change doc |

Update living specs to reflect what was **actually shipped**, including any adjustments discovered during implementation.

## 2. Archive with a Completion Date Prefix

Move the active change folder or file into the archive directory with its completion date (`YYYY-MM-DD-`):

- Structured layout:
  `docs/changes/<change-name>/` → `docs/changes/archive/YYYY-MM-DD-<change-name>/`
- Flat brownfield layout:
  `docs/<FEATURE_DESIGN>.md` → `docs/archive/YYYY-MM-DD-<FEATURE_DESIGN>.md`

Optionally add a one-line status header at the top of the archived doc (for example, `- **Status**: Implemented (YYYY-MM-DD)`).

## 3. Repair All Relative Links

Moving a file changes its directory depth. Immediately check and fix:

- Outgoing relative links inside the archived doc (for example, `../../specs/architecture.md` → `../../../specs/architecture.md`, or `UI_UX_SPEC.md` → `../UI_UX_SPEC.md`).
- Incoming links from `AGENTS.md`, `docs/specs/*`, `README.md`, or other docs pointing to the old active path.

## 4. Prune Context Rot

Before finishing, do a quick hygiene sweep across the touched living docs:

- Delete obsolete rules, removed modules, superseded workarounds, and stale "planned / TODO" notes.
- Resolve any contradiction between `AGENTS.md` and `docs/specs/`—if they disagree, check the code and fix the stale doc immediately.
- Verify no machine-specific paths, temporary notes, or unverified commands slipped in.
