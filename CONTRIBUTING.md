# Contributing to ai-dev-levels

Thank you for your interest in contributing. This project is a living document — real-world experience improves it.

## What We Welcome

- **New patterns** — workflows that work at a specific level, not yet covered
- **Failure modes** — things that go wrong, with concrete recovery steps
- **Tool updates** — new tools worth mentioning, outdated ones to remove
- **Corrections** — factual errors, broken links, outdated information
- **Translations** — guides in languages other than English and Turkish

## What We Don't Accept

- Promotional content for specific tools or services
- Changes that remove the framework attribution to Dan Shapiro
- Rewrites that change the fundamental structure of a guide

## How to Contribute

1. Fork the repository
2. Create a branch: `git checkout -b fix/level3-failure-mode`
3. Make your changes
4. Open a pull request with a clear description of what changed and why

## Naming Convention

Guide files follow this pattern:

```
guides/level[N]-ai-guideline.md
```

Do not rename existing files — external links may depend on them.

## Style Guide

- Write in the same voice as the existing guides: direct, practical, no filler
- Use concrete examples, not abstract descriptions
- Every "do this" should have a "why"
- Failure modes need: symptom + root cause + recovery + prevention

## Language

English is the primary language of this repository.

- `README.md` — English (primary)
- `README.tr.md` — Turkish
- Guides: `level[N]-ai-guideline.md` → English, `level[N]-ai-guideline.tr.md` → Turkish
- When updating an English guide, update the corresponding Turkish guide or note in the PR why it was not updated

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/) format:

```
type(scope): description
```

Common types for this repo:
- `docs` — content changes to guides or documentation files
- `fix` — corrections to broken links, typos, or inaccurate information
- `chore` — maintenance, governance files, CI configuration

Examples: `docs(guides): add failure mode for level 3`, `fix(level2): correct broken link`

## Questions

Open an issue if you're unsure whether a contribution fits.
