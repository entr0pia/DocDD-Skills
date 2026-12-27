# DocDD

English | [简体中文](README.zh-CN.md)

Lightweight **Document-Driven Development** skills for modern AI coding agents.

DocDD treats concise, living Markdown as an agent's external memory and alignment layer: settle intent and boundaries in text before writing code, let capable models plan execution dynamically, then fold durable truths back into evergreen specs and archive finished designs to prevent context rot.

## Installation

Install all skills globally with the [Skills CLI](https://skills.sh/):

```bash
npx skills add entr0pia/DocDD-Skills -g
```

Or pick only the skill you need:

```bash
# Core workflow only (ideal for CLI, backend, or library repos)
npx skills add entr0pia/DocDD-Skills@docdd -g

# UI/UX contracts & anti-over-output guardrails (for UI-bearing apps)
npx skills add entr0pia/DocDD-Skills@docdd-ui-spec -g
```

Omit `-g` to install into the current project instead of globally.

## Skills

- **[`docdd`](skills/docdd/SKILL.md)** — Core thin documentation lifecycle:
  - Bootstrap or audit a lean `AGENTS.md`
  - Maintain evergreen architecture specs
  - Draft focused feature design docs before coding without static task checklists
  - Fold durable rules back into living specs, archive completed designs, and prune stale context
- **[`docdd-ui-spec`](skills/docdd-ui-spec/SKILL.md)** — Taste-agnostic UI/UX specification & restraint guardrails:
  - Codify a project's own tokens, layout shell, component reuse boundaries, and interaction contracts
  - Retrofit specs onto existing UI codebases without inventing fiction
  - Curb AI UI over-generation (redundant helper text, decorative non-interactive badges, nested card boxes, emphasis inflation, and speculative widgets)

## Usage

Once installed, trigger the skills with short, natural prompts:

- `"Set up DocDD for this repo."`
- `"Write an AGENTS.md for this codebase."`
- `"Design webhook verification first—don't code yet."`
- `"Write a UI/UX spec for this app."`
- `"Done—sync the specs and archive the design doc."`

## Notes & Musings

A few honest thoughts behind why this repository is built the way it is:

### Why "DocDD" instead of "DDD"?
Say "DDD" to ten engineers and nine will hear Domain-Driven Design. Calling it **DocDD** avoids the collision while pointing straight at the habit: keep docs alive so both humans and agents work off the same map.

### Thin harnesses for smarter models
A quiet version of *The Bitter Lesson* is playing out in AI coding. Earlier on, heavy harnesses—rigid multi-stage state machines, bloated 5,000-word specs, and pre-authored 40-item task checklists—helped weaker models stay on track. With modern frontier models, that same bureaucracy backfires: too much prescriptive noise degrades attention and turns into micromanagement.

DocDD deliberately cuts the fat. Write down what the model *cannot* guess from training data—product intent, explicit non-goals, architectural invariants, tricky platform gotchas, and interface contracts—and skip the static step-by-step checklists. Let the model plan execution dynamically.

### Why `[year].[quarter].[patch]` versioning?
Frontier models practically turn over a generation every quarter now. What feels lightweight today may already feel too heavy by next quarter. Versioning by `[year].[quarter].[patch]`—like `2026.4.0`—is a built-in reminder to revisit these skills every quarter and trim whatever smarter models no longer need.

### Context rot is real
More documentation is not better documentation. Contradictory specs, half-finished proposals left lying around, and stale file trees actively make agents dumber. That is why the fold-and-archive step matters just as much as writing the initial design: once a feature ships, promote what stays true into evergreen specs, archive the change doc with a date stamp, fix relative links, and delete anything that no longer reflects reality.

### Why TDD is not included here
Documentation and specs are *soft, probabilistic constraints* meant for a model to read. Tests, compilers, and type systems are *hard, deterministic verifiers* meant for a machine to run.

"Thin docs + hard verification" is a strong pairing—especially in maintenance-heavy codebases and logic-dense modules. Still, TDD is deliberately out of scope here. Plenty of mature, battle-tested TDD skills already exist; grab one that fits your stack and pair it alongside DocDD instead of bundling everything into one monolith.

### Why `docdd-ui-spec` is separate (and taste-agnostic)
Visual craft is best handled by dedicated design skills or your framework's own design guide, so DocDD does not prescribe a visual style. What *does* belong here is recording the tokens and interaction contracts your project chose—and pushing back against current models' tendency to over-generate interfaces with extra helper captions, decorative badges, nested card boxes, and unrequested widgets. Keeping `docdd-ui-spec` separate lets pure backend or CLI repos stay clean while giving UI apps a focused restraint layer.

### Where this came from
Everything here was distilled from daily use across real greenfield and brownfield projects—desktop and mobile—stripped back to the parts that actually survived contact with shipping code.

## License

[MIT](LICENSE) © 2026 entr0pia
