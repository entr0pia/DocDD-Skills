---
name: docdd-ui-spec
description: >-
  Taste-agnostic UI/UX specification and UI restraint skill for web, desktop,
  and mobile apps. Use when writing, retrofitting, or auditing a UI/UX spec
  (ui-ux.md, UI_UX_SPEC.md), locking in design tokens, component reuse rules, or
  interaction contracts, or reviewing and trimming over-generated UI clutter
  (redundant helper captions, decorative badges, nested cards, extra widgets).
license: MIT
metadata:
  author: entr0pia
  version: "2026.4.0"
---

# DocDD UI/UX Spec — Contracts & Restraint

This skill captures a project's **own** UI system, interaction contracts, and restraint boundaries in a living specification (`docs/specs/ui-ux.md`, or the repository's existing path such as `docs/UI_UX_SPEC.md`). It stays strictly taste- and stack-agnostic: pair it with dedicated visual design skills or your framework's design guide for aesthetics, and use this skill to codify and enforce what your project chose.

## 1. Curb AI UI Over-Output

Current models routinely over-generate UI chrome, explanatory prose, and speculative controls unless explicitly restrained. Unless the user's brief asks for them, document and enforce clear guardrails against:

- **Redundant micro-copy**: Small explanatory helper text beneath self-evident controls, verbose filler, or unnecessary subtitles. Let layout, labels, and control states speak for themselves.
- **Decorative chrome**: Unrequested non-interactive badges, chips, eyebrow kickers, emoji clutter in dialogs or buttons, synthetic live indicators, or nested card-inside-card cages where spacing or a clean divider suffices.
- **Emphasis & control inflation**: Multiple competing primary buttons in one view, button clusters where a segmented toggle/tab/select/switch belongs, or custom one-off controls when a standard component exists.
- **Speculative widgets**: Unrequested KPI strips, summary banners, extra confirmation dialogs, or placeholder controls outside the requested workflow.

## 2. What Belongs in a Living UI/UX Spec

Keep paths stable and prefix-free. Include only sections relevant to the application:

1. **Design Principles & Restraint**: Three to five concrete rules expressing the product's tone (token-driven theming, honest loading/error states, copy voice, accessibility baseline) plus the anti-over-output boundaries above.
2. **Shell & Spatial Layout**: Top-level navigation structure, persistent state boundaries across view switches, responsive or minimum-window rules, and optional reference screenshots stored under `docs/screenshots/`.
3. **Design Tokens**: Theme and semantic color roles (light/dark/high-contrast) with contrast rules, typography scale and font roles, and spacing/radius/elevation steps.
4. **Component Reuse Mapping**: Which standard framework or design-system primitives map to which UI roles so agents stop reinventing base controls.
5. **Interaction Contracts**: Explicit rules that agents frequently break when undocumented:
   - What triggers computation or network calls (manual submit vs live update vs mode or format switches)
   - When stale errors, validation badges, or in-flight async results are cleared or discarded
   - Keyboard shortcuts, platform modifier differences, focus rules, or gesture behavior
   - Internationalization (i18n) synchronization and accessibility hooks
6. **Review Checklist (Do / Don't)**: A compact table of the project's highest-signal visual and behavioral invariants alongside UI acceptance checks.

## 3. Greenfield vs Brownfield Workflow

### Greenfield
- Align on principles, tokens, component mapping, and core interaction contracts early, before UI code sprawls.
- Keep the initial spec thin; fold newly stabilized patterns in as features ship.

### Brownfield Retrofit
- Inspect actual theme files, design tokens, shared components, layouts, and recent UI commits first—document what the application really uses, not an idealized fiction.
- Call out obvious visual or behavioral inconsistencies separately so the user can decide whether to normalize them or keep them as-is.
- Link the finished spec from `AGENTS.md` with an explicit instruction to read it before modifying layouts, styles, copy, or interaction flows.

## 4. Pre-Delivery Check

Before finishing any UI change:

- Verify new controls reuse existing tokens and mapped components instead of hardcoded colors, ad-hoc spacing, or custom base widgets.
- Confirm interaction contracts hold (mode/format switches, stale error clearing, async loading states, shortcuts, and i18n keys).
- Strip any unrequested helper captions, decorative non-interactive badges, nested card boxes, or speculative widgets introduced during implementation.
- Inspect rendered states across supported themes and boundary viewport/window sizes whenever preview or screenshot tools are available.
