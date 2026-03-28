# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A documentation-only guide series translating Dan Shapiro's five-level AI-assisted development framework into actionable guides. There is no build system, test runner, or application code.

## CI

A GitHub Actions workflow (`.github/workflows/markdown-links.yml`) runs on PRs and pushes to `master`. It validates all markdown links using `.github/markdown-link-check-config.json`. There is no local lint command — link validity is checked only in CI.

## File Naming

Guide files follow a fixed pattern: `guides/level[N]-ai-guideline.md`. Do not rename existing files — external links depend on current filenames.

Language variants:

- No suffix (`.md`) → English (primary)
- `.tr.md` → Turkish
- `.en.md` → English (deprecated, no longer used)
- `README.md` → English, `README.tr.md` → Turkish

## Guide Structure

Every guide follows the same standardized sections: mindset, tooling, core patterns, failure modes, pitfalls, transition checklist, maturity checklist.

Failure-mode sections must include: symptom + root cause + recovery + prevention.

## Writing Conventions

- Direct, practical, low-filler tone — no abstract descriptions
- Every recommendation needs a rationale ("do this" + "why")
- Do not remove or alter attribution to Dan Shapiro's framework

## What Not to Do

- Do not add promotional content for specific tools
- Do not rewrite the fundamental structure of a guide
- Do not rename existing guide files
