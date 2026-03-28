# Copilot Instructions for `ai-dev-levels`

## Build, test, and lint

There is no project build, test, or lint automation configured in this repository.

- No `package.json`, `pyproject.toml`, `Makefile`, `go.mod`, or equivalent toolchain files are present.
- A markdown link check workflow runs via `.github/workflows/markdown-links.yml` on PRs and pushes to `master`.

This repository is documentation-first; validation beyond link checking is done through careful content review of changed markdown files.

## High-level architecture

This repo is a guide system, not an application codebase.

- `README.md` is the English entry point: it explains the five-level model, links each guide, and defines the series-level structure used by all guides.
- `README.tr.md` is the Turkish landing page with the same high-level framing for TR readers.
- `guides/` holds the core content by level. Each file represents one maturity stage in the same conceptual progression:
  - `level1` (developer uses AI as tool)
  - `level2` (developer + AI writing partnership)
  - `level3` (developer manages AI output)
  - `level4` (spec-driven PM mode)
  - `level5` (verification/pipeline-centric operation)
- `CONTRIBUTING.md` defines contribution boundaries, naming conventions, writing style, and language expectations.

The key dependency flow is conceptual rather than technical: top-level README files route readers into level guides, and guides are interlinked so each level points to adjacent levels in the progression.

## Key conventions

Follow these repository-specific conventions when editing or adding content:

- **Guide naming is fixed and predictable:** `guides/level[N]-ai-guideline.md` (English) and `guides/level[N]-ai-guideline.tr.md` (Turkish).
- **Do not rename existing guide files**; external links may depend on current filenames (`CONTRIBUTING.md`).
- **Language split is explicit:**
  - `README.md` in English (primary language)
  - `README.tr.md` in Turkish
  - English guides use no suffix (`.md`); Turkish guides use `.tr.md` suffix.
- **Series structure is standardized across guides:** mindset, tooling, core patterns, failure modes, pitfalls, transition checklist, maturity checklist (as described in `README.md`).
- **Writing tone is part of the project contract:** direct, practical, low-filler, concrete examples, and each recommendation should include rationale (`CONTRIBUTING.md`).
- **Failure-mode sections should be actionable:** include symptom, root cause, recovery, and prevention (`CONTRIBUTING.md`).
- **Preserve attribution constraints:** do not remove framework attribution to Dan Shapiro (`CONTRIBUTING.md`).
