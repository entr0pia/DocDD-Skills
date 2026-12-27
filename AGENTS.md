# AGENTS.md

Technical guide for AI coding agents working on `DocDD-Skills`.

## Repository Overview

`DocDD-Skills` is an open-source Agent Skills repository providing a lightweight, model-friendly Document-Driven Development workflow and a companion UI/UX spec restraint skill. Skills, `AGENTS.md`, and `README.md` must be written in English; `README.zh-CN.md` is maintained as the Simplified Chinese companion README. All files are licensed under MIT.

```text
DocDD-Skills/
├── AGENTS.md                        # Repository guide (this file)
├── LICENSE                          # MIT License
├── README.md                        # English user-facing installation, usage, and philosophy
├── README.zh-CN.md                  # Simplified Chinese README
└── skills/
    ├── docdd/
    │   ├── SKILL.md                 # Core DocDD workflow entrypoint
    │   └── references/
    │       ├── agents-md.md         # Guide for authoring lean AGENTS.md files
    │       ├── living-specs.md      # Guide for evergreen architecture specs
    │       ├── change-design.md     # Guide for thin in-flight feature design docs
    │       └── archive-hygiene.md   # Guide for folding truths back, archiving, and pruning rot
    └── docdd-ui-spec/
        └── SKILL.md                 # Taste-agnostic UI/UX spec & anti-over-output skill
```

## Authoring Invariants

1. **Practice Thin Docs**: Keep each `SKILL.md` concise and push detailed guidance into `references/` only when progressive disclosure genuinely pays off. Do not turn instructions into rigid bureaucratic checklists.
2. **Stay Taste- and Stack-Agnostic**: Capture engineering structure, UI contracts, and universal anti-over-output guardrails without hardcoding a single programming language, framework, or personal visual aesthetic.
3. **Keep Scope Clean**: TDD and visual aesthetic design are intentionally out of scope. Users pair these skills with dedicated testing or frontend-design skills when needed.
4. **Skill Spec Compliance & Versioning**: Every `skills/*/SKILL.md` must keep valid YAML frontmatter with `name`, `description`, and `metadata.version` using `[year].[quarter].[patch]` format (for example, `2026.4.0`) so `npx skills add` and agent loaders discover it cleanly.
5. **Repo Hygiene**: Never commit machine-specific paths, user home paths, or scratch transcripts. Verify all relative markdown links whenever files are added, renamed, or moved.
