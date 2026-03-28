# ai-dev-levels

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Markdown Links](https://github.com/suayip-isik/ai-dev-levels/actions/workflows/markdown-links.yml/badge.svg?branch=master)](https://github.com/suayip-isik/ai-dev-levels/actions/workflows/markdown-links.yml)
[![Turkish](https://img.shields.io/badge/lang-TR-red.svg)](README.tr.md)

> A practical guide series for developers at every stage of AI-assisted development — from first autocomplete to fully autonomous software factories.

---

## Background

In January 2026, Dan Shapiro (CEO of Glowforge) published [**"The Five Levels: from Spicy Autocomplete to the Dark Factory"**](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) — a framework that quickly became one of the most widely discussed models for understanding how developers evolve their relationship with AI.

Shapiro modeled his framework on the NHTSA's five levels of driving automation. The analogy is precise: just as most people thought Tesla Autopilot (Level 2) was "almost self-driving," most developers today think they are done at Level 2. They are not.

This repository translates that framework into actionable, production-ready guides for each level.

---

## The Five Levels

| Level | Role                  | Bottleneck             | Core Question                 |
| ----- | --------------------- | ---------------------- | ----------------------------- |
| **1** | Developer, AI as tool | Knowledge access speed | "What can AI do for me?"      |
| **2** | Developer + AI        | Writing speed          | "How do I work alongside AI?" |
| **3** | Developer → Manager   | Review capacity        | "What did AI produce?"        |
| **4** | Manager → PM          | Spec clarity           | "What do I want to exist?"    |
| **5** | PM → Executive        | Verification system    | "What should exist?"          |

Each level is a categorical shift — not just a faster version of the previous one. The jump from Level 2 to Level 3 requires a fundamentally different workflow. So does every jump after that.

---

## Guides

| Guide                                                                       | Level        | Status       |
| --------------------------------------------------------------------------- | ------------ | ------------ |
| [Level 1 — Spicy Autocomplete](guides/level1-ai-guideline.md)               | Beginner     | ✅ Available |
| [Level 2 — Junior Developer Partnership](guides/level2-ai-guideline.md)     | Intermediate | ✅ Available |
| [Level 3 — Managing the AI Developer](guides/level3-ai-guideline.md)        | Advanced     | ✅ Available |
| [Level 4 — PM Mode: Spec-Driven Development](guides/level4-ai-guideline.md) | Expert       | ✅ Available |
| [Level 5 — The Dark Factory](guides/level5-ai-guideline.md)                 | Frontier     | ✅ Available |

### Where Are You?

Not sure which level you're at? Each guide opens with a self-assessment checklist. Start with the level that sounds most familiar and work your way up.

**Quick heuristic:**

- Writing most of the code yourself, AI fills in gaps → **Level 1–2**
- AI writes code, you read every diff → **Level 3**
- You write specs, AI implements, you check test results → **Level 4**
- You define business goals, the system ships → **Level 5**

---

## What's in Each Guide

Every guide in this series follows the same structure:

- **Mindset** — What changes at this level, what doesn't
- **Tooling** — Setup and configuration for this level
- **Core patterns** — How to work effectively
- **Failure modes** — What goes wrong and how to recover
- **Pitfalls** — The traps that keep developers stuck
- **Transition checklist** — Criteria to move to the next level
- **Maturity checklist** — Are you really at this level?

---

## Repo Structure

```
ai-dev-levels/
├── guides/
│   ├── level1-ai-guideline.md
│   ├── level1-ai-guideline.tr.md
│   ├── level2-ai-guideline.md
│   ├── level2-ai-guideline.tr.md
│   ├── level3-ai-guideline.md
│   ├── level3-ai-guideline.tr.md
│   ├── level4-ai-guideline.md
│   ├── level4-ai-guideline.tr.md
│   ├── level5-ai-guideline.md
│   └── level5-ai-guideline.tr.md
├── README.md          ← English
└── README.tr.md       ← Turkish
```

---

## Contributing

Contributions are welcome. If you have real-world experience at any level — patterns that worked, failure modes not covered, tools worth adding — please open an issue or submit a pull request.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Credit

This guide series is based on Dan Shapiro's framework:

> Shapiro, Dan (2026). _The Five Levels: from Spicy Autocomplete to the Software Factory._ [danshapiro.com](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)

The guides in this repository are original elaborations of that framework — not translations or reproductions of the original post.

---

## License

[MIT](LICENSE) — free to use, share, and adapt with attribution.
