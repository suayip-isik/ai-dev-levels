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

- `README.md` — English
- `README.tr.md` — Turkish
- Guides are currently in Turkish; English translations are welcome

## Questions

Open an issue if you're unsure whether a contribution fits.
