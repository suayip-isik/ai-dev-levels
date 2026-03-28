# Level 3 AI-Assisted Development Guide

### From Building with AI to Managing AI

> **This guide is the first book in Dan Shapiro's 5 Levels series.**
> It is designed to be read together with the Level 4 guide.
>
> **The essence of Level 3:** You are no longer the developer writing the code.
> AI writes the code, and you manage it. Not just your workflow—your role changes.

---

## About This Series

| Guide                                             | Level       | Role                    | Bottleneck          |
| ------------------------------------------------- | ----------- | ----------------------- | ------------------- |
| **This guide**                                    | **Level 3** | **Developer → Manager** | **Review capacity** |
| [Level 4 Guide](../guides/level4-ai-guideline.md) | Level 4     | Manager → PM            | Spec clarity        |

**Where are you now?**

You are in Level 3 if:

- You actively build with AI and review every line
- You use Cursor, Claude Code, or similar tools for large features
- You feel uncomfortable merging AI-generated code without reading it
- You read most diffs line by line

You are ready to move to Level 4 if:

- Your test coverage is at 70%+ and you trust your tests
- You can form a clear implementation plan before building a feature
- You are starting to trust test outcomes instead of reading 80% of AI-generated code

---

## Table of Contents

1. [Mindset: How Level 3 Thinks](#1-mindset-how-level-3-thinks)
2. [Tool Setup and Configuration](#2-tool-setup-and-configuration)
3. [Code Generation: Assigning Work to AI](#3-code-generation-assigning-work-to-ai)
4. [Diff Review: The Manager's Eye](#4-diff-review-the-managers-eye)
5. [Error Handling and Debugging](#5-error-handling-and-debugging)
6. [Refactoring and Technical Debt](#6-refactoring-and-technical-debt)
7. [Introduction to Test Writing](#7-introduction-to-test-writing)
8. [Effective Communication with AI](#8-effective-communication-with-ai)
9. [Level 3 Pitfalls](#9-level-3-pitfalls)
10. [Failure Modes and Recovery](#10-failure-modes-and-recovery)
11. [Preparing to Transition to Level 4](#11-preparing-to-transition-to-level-4)
12. [Level 3 Maturity Checklist](#12-level-3-maturity-checklist)

---

## 1. Mindset: How Level 3 Thinks

### What Level 3 Is—and Is Not

Level 3 is categorically different from Level 2. The difference is this:

|                | Level 2                   | Level 3                     |
| -------------- | ------------------------- | --------------------------- |
| **Role**       | Developer writing with AI | Manager reviewing AI output |
| **Daily work** | You write, AI completes   | AI writes, you review       |
| **Focus**      | Line-level production     | Whole-system validation     |
| **Speed gain** | Faster writing            | More parallel work          |
| **Main limit** | Writing speed             | Review capacity             |

**The central truth of Level 3:** You are no longer writing the code yourself. That's the good news. The bad news: now you need to read all code that gets produced. At first, this doesn't feel better—it feels worse.

As Shapiro says: _"For most people, this feels like things are getting worse."_ That's normal. It passes.

### The Core Equation of Level 3

```
┌──────────────────────────────────────────────┐
│             LEVEL 3 EQUATION                 │
│                                              │
│   AI Produces + You Review = Speed           │
│                                              │
│   Avoiding review sends you back to Level 2. │
│   Systematizing review opens Level 4.        │
└──────────────────────────────────────────────┘
```

### Accepting the Role Shift

Most developers moving into Level 3 make these mistakes:

**❌ Mistake 1: Continue writing code yourself**
After AI generates code, saying "no, I'd do it this way" and rewriting from scratch means going back to Level 2. Correct AI output—don't rewrite everything.

**❌ Mistake 2: Feeling forced to read everything blindly**
In Level 3, you do read every line—but you should do it _intentionally_, not mechanically. Reading without knowing what you're looking for is a waste of time.

**❌ Mistake 3: Asking AI for approval at every step**
"Should I do it this way?", "Is this appropriate?", "How should I do it?" — these are Level 2 behaviors. In Level 3, you give clear directives, AI produces, you review.

**✅ Correct approach:**
Give directive → Let AI produce → Review with purpose → Fix or approve → Continue.

---

## 2. Tool Setup and Configuration

### 2.1 Tool Selection

At Level 3, tool choice is critical. Inline completion tools (Copilot basic mode) are Level 2 tools. For Level 3, you need **agentic** tools:

| Tool                    | Level | Description                                   |
| ----------------------- | ----- | --------------------------------------------- |
| GitHub Copilot (inline) | 2     | Line completion — insufficient for Level 3    |
| Cursor (Agent mode)     | 3-4   | File-based changes, context-aware             |
| Claude Code             | 3-4   | Terminal-based, multi-file, strong context    |
| Windsurf                | 3-4   | Cursor alternative with integrated agent mode |

**Recommendation:** Use Claude Code or Cursor's Agent mode. You cannot reach Level 3 with tools operating only in line-completion mode.

### 2.2 Claude Code Setup

```bash
# Installation
npm install -g @anthropic-ai/claude-code

# Start at project root
claude

# Initial configuration — run this command once per project
/init
```

The `/init` command creates a base `CLAUDE.md` for your project. Customize it—this file determines how AI understands your project.

### 2.3 CLAUDE.md: Level 3 Version

At Level 3, CLAUDE.md can be simpler than at Level 4. Primary goal: help AI understand project structure and coding standards.

```markdown
# [Project Name] — Claude Directive

## What This Project Is

[2-3 sentences: what it does and tech stack.]

## Technology Stack

- Language: [Python 3.12 / TypeScript 5 / etc.]
- Framework: [FastAPI / Next.js / etc.]
- Database: [PostgreSQL / MongoDB / etc.]
- Test: [pytest / Jest / etc.]

## Coding Standards

- Function naming: [snake_case / camelCase]
- Every public function should have a short comment line
- Avoid magic numbers; define constants
- Do not silently swallow errors

## Things It Must Not Do

- Do not modify the .env file
- Do not touch migration files
- Do not delete or disable tests

## In Case of Uncertainty

Do not implement what you are unsure about. Explain and ask.
```

### 2.4 Editor Configuration

In Level 3, your editor's diff-view quality directly affects productivity. Use these settings:

**For VS Code:**

```json
// settings.json
{
  "diffEditor.renderSideBySide": true,
  "diffEditor.ignoreTrimWhitespace": false,
  "editor.minimap.enabled": false,
  "git.alwaysShowStagingArea": true
}
```

**Useful VS Code extensions:**

- `GitLens` — line-level author history and blame context
- `Git Graph` — branch and commit history visualization
- `Error Lens` — inline error display

### 2.5 Git Configuration

At Level 3, AI will try to commit frequently. Apply this setup to keep commit history readable:

```bash
# Commit message template
git config --global commit.template ~/.gitmessage

# ~/.gitmessage contents:
# <type>(<scope>): <short description>
#
# Types: feat | fix | test | docs | refactor | chore
# Scope: affected module/component name
#
# Example: feat(auth): add user registration endpoint
```

**Branch strategy:** Open a branch for each feature. If AI goes in the wrong direction, you can return to a clean start with `git checkout main`.

```bash
git checkout -b feature/short-description
# Work with AI
# If you like it: git merge feature/short-description
# If you don't: git branch -D feature/short-description
```

---

## 3. Code Generation: Assigning Work to AI

### 3.1 Setting Task Size Correctly

The most critical Level 3 skill is assigning work at the right size. Tasks that are too small pull you back to Level 2; tasks that are too large produce unreviewable output.

**Task size guide:**

| Task size  | Example                    | Result              |
| ---------- | -------------------------- | ------------------- |
| Too small  | "fix this line"            | Level 2 behavior    |
| Right size | "implement this endpoint"  | Level 3 behavior    |
| Too large  | "write entire auth system" | Unreviewable output |

**Practical rule:** If a task can be completed in 1-2 hours, its size is right. If it will take longer, split it.

### 3.2 Level 3 Task Format

At Level 3, task format is not as formal as Level 4, but it should not be as loose as Level 2 either.

**Basic format:**

```
[What to do] + [Important constraints] + [Expected output]
```

**Examples:**

```
❌ Level 2 (too loose):
"Write a user creation function"

✅ Level 3 (clear enough):
"Add a create_user function to src/services/user_service.py.
Parameters: email (str), password (str), role (str, default='user').
Hash the password with bcrypt and return a User object.
Raise ValueError if email already exists."

❌ While transitioning to Level 4 (too formal, unnecessary for now):
"Implement the spec in tasks/active/...,
meet acceptance criteria, complete the DoD list"
```

### 3.3 Providing Context

AI needs the right context to produce the right code. At Level 3, you manage context manually.

**Add these to every task:**

- Tell it which file to modify
- Point to where the relevant existing code is
- Specify the pattern you're using

```bash
# Open the related file first
# Then assign the task:

"Check src/services/payment_service.py.
Add a refund_payment function using the same pattern
as the existing create_payment function.
Parameters: payment_id (str), amount (float).
Use Stripe API and import the existing Stripe client."
```

### 3.4 Habit of Asking for a Plan

At Level 3, asking AI for a plan before every large task prevents wrong turns. Keep this habit when you move to Level 4.

```
"We will add a new Order model under src/models/.
First, tell me what you will do—do not write code yet.
Which files will you touch, and what structure do you suggest?"
```

When evaluating the plan, check:

- Will it touch a file you do not want changed?
- Does it suggest an approach you do not understand?
- Is there a dependency it missed?

If the plan has issues, fix the plan first, then ask it to implement.

### 3.5 Incremental Generation

Do not generate large changes in one shot—generate incrementally. Each stage must be reviewable.

```
# ❌ One shot:
"Write the entire user management system"

# ✅ Incremental:
Step 1: "Write the User model"
  → Review and approve
Step 2: "Write the UserRepository class"
  → Review and approve
Step 3: "Write the UserService"
  → Review and approve
Step 4: "Write API endpoints"
  → Review and approve
```

---

## 4. Diff Review: The Manager's Eye

A large part of daily work in Level 3 is diff review. As Shapiro says: _"Your life becomes diffs."_ Doing this systematically improves quality and protects your time.

### 4.1 Define the Goal of Review

Reading every line with equal attention is slow and inefficient. The goal of review is **finding issues** and validating correctness. Read with a target in mind.

**What to look for in review:**

1. Logic error — is the algorithm wrong?
2. Security vulnerability — is user input validated?
3. Error handling — are exceptions handled?
4. Scope drift — was something changed that you didn't ask for?
5. Standards violation — are CLAUDE.md rules followed?

### 4.2 Review Speed Tiers

Not every change requires the same depth of review. Tune review depth based on risk:

**Quick scan (1-2 min):**

- Comment/docstring updates
- Variable naming fixes
- Small formatting changes
- Test file additions (structure, not logic)

**Standard review (5-15 min):**

- New function or method
- Modifying an existing function
- Adding a new dependency
- Configuration changes

**Deep review (15-30 min):**

- Auth and security code
- Database operations (especially writes)
- Payment and sensitive data processing
- New external service integration
- Migration files

### 4.3 Review Checklist

For every standard or deep review, run these checks:

```
□ Does the function/method do the correct thing?
□ Are error paths handled?
□ Is user input validated?
□ Did it touch an unnecessary file?
□ Are there magic numbers or hardcoded strings?
□ Any TODOs or temporary debug code left behind?
□ Was a new dependency added? (is it necessary?)
□ Is naming consistent?
```

### 4.4 Diff Reading Techniques

**List all changed files first:**

```bash
git diff --stat main
# See global picture: how many files, how many changed lines
```

**Go to high-risk files first:**

```bash
git diff main -- src/auth/
git diff main -- src/models/
git diff main -- migrations/
```

**Read in small units:**

```bash
# Single file
git diff main -- src/services/user_service.py

# Single function (with grep)
git diff main | grep -A 30 "def create_user"
```

### 4.5 What to Do When You Find a Problem

**Small issue** (naming, missing comment):

```
"In create_user in user_service.py,
email parameter name should be 'email' instead of 'e'.
Make only this change."
```

**Medium issue** (logic bug, missing validation):

```
"create_user has no email format validation.
Add @ and domain checks; raise ValueError when invalid.
Update only this function and touch nothing else."
```

**Major issue** (wrong approach, security flaw):

```bash
# Revert change and redirect
git checkout -- src/services/user_service.py

# Then reassign:
"You are storing password in plain text. This is unacceptable.
Use bcrypt. First explain how you will do it."
```

---

## 5. Error Handling and Debugging

### 5.1 Ask AI for Error Analysis

In Level 3, pasting an error message and saying "fix this" is Level 2 behavior. In Level 3, you ask AI to analyze first, then fix.

```
# ❌ Level 2:
[paste error message]
"Fix this"

# ✅ Level 3:
[paste error message]
"Explain the root cause of this error. If there can be multiple causes,
list them. Then suggest a fix based on the most likely cause.
Explain your approach before writing code."
```

### 5.2 Debug Steps

Before delegating debugging to AI in Level 3, do this:

```
1. Copy the full error message exactly (including stack trace)
2. Identify under what condition the error occurs
3. Note what the latest change was
4. Then provide it to AI
```

**Template for assigning AI a debug task:**

```
Error message:
[full error text]

Context: [what you were doing]
Latest change: [latest commit or change]
Related files: [which files are involved]

Analyze and explain the root cause. Suggest a fix.
```

### 5.3 Debug Data AI Cannot Produce

Some debug data exists only in the running system. AI cannot access it; collect it yourself:

```bash
# Check logs
tail -f logs/app.log

# Check database state
psql -c "SELECT * FROM users WHERE id = 'problem-id';"

# Check request/response
curl -v http://localhost:8000/api/endpoint
```

After collecting this data, provide it to AI—then AI can do concrete analysis based on real signals, not abstractions.

### 5.4 Regression Tests

When a bug is fixed, also ask AI to write a regression test with the fix:

```
"Fix this bug and also write a test that guarantees
it does not recur.
Test name:
test_[error_description]_does_not_regress"
```

---

## 6. Refactoring and Technical Debt

### 6.1 The Right Time to Refactor

At Level 3, AI generates code fast—which also means technical debt accumulates fast. Schedule refactoring periodically.

**Signals that refactoring is needed:**

- You see the same pattern in three or more places
- A function exceeds 50 lines
- AI says "this part is complex" while implementing
- You ask "why is this like this?" during review

### 6.2 Safe Refactoring Approach

At Level 3, AI can go in the wrong direction during refactoring. To stay safe:

```bash
# Before refactor: clean branch
git checkout -b refactor/user-service-cleanup

# Refactor task:
"Refactor src/services/user_service.py.
Goal: every function must be max 30 lines.
Change ONLY code structure, do not change behavior.
All existing tests must still pass after refactor."

# Post-refactor check:
pytest tests/unit/test_user_service.py -v
```

**Critical rule:** Always include "do not change behavior" and "tests must pass" in refactor tasks. Without these constraints, AI may introduce unexpected changes.

### 6.3 Splitting Large Refactors

Do not assign large refactors in one shot:

```
❌ "Migrate the entire auth module to modern architecture"

✅ Step 1: "Analyze current structure under auth/ and list what should change"
   Step 2: "Refactor token_service.py"
   Step 3: "Refactor session_service.py"
   Step 4: "Update auth_middleware.py"
```

---

## 7. Introduction to Test Writing

In Level 3, writing tests is not mandatory—but testing is the single biggest blocker to reaching Level 4. This section covers setting up test infrastructure from scratch and having AI write tests.

### 7.1 Why You Should Write Tests

In Level 3, tests are not just for now—they are for your transition to Level 4. Without tests, you cannot say "merge without reading the diff" in Level 4, because nothing else guarantees correctness.

```
Without tests:         With tests:
AI produces            AI produces
You read               Tests run
You approve/fix        You only inspect failures
                       (reading becomes optional)
```

### 7.2 Setting Up Initial Test Infrastructure

If you have no testing experience, start from zero. Ask AI to set it up:

```
"Set up pytest infrastructure for this project.
Do the following:
1. Add pytest and required dependencies to pyproject.toml
2. Create tests/ directory (with unit/ and integration/ subdirectories)
3. Create conftest.py
4. Write one sample unit test: tests/unit/test_example.py
5. Verify pytest runs successfully

When setup is complete, I expect pytest to return green output."
```

### 7.3 Having AI Write Tests

How to request tests for an existing function:

```
"Write unit tests for calculate_discount
in src/services/user_service.py.

Each test must cover:
- Happy path: normal discount calculation
- Edge case: 0% discount (non-bronze tier)
- Edge case: price is 0
- Error case: invalid tier

Test file: tests/unit/test_user_service.py
Test name format: test_[what]_[condition]_[expected_result]"
```

### 7.4 Test-First Approach for New Code

Build the habit: test first, then implementation for each new function. This is core Level 4 behavior; start practicing in Level 3:

```
"We will add validate_card_number
to src/services/payment_service.py.

Write tests first in tests/unit/test_payment_service.py.
Tests must cover:
- Valid 16-digit card → True
- 15-digit card → False
- Card number containing letters → False
- Empty string → False

After writing tests, implement the function.
Verify all tests pass."
```

### 7.5 Tracking Coverage

Track test coverage regularly. The 80% target is the minimum threshold for transitioning to Level 4.

```bash
# Run with coverage
pytest --cov=src --cov-report=term-missing

# View report in browser
pytest --cov=src --cov-report=html
open htmlcov/index.html
```

**To ask AI to close coverage gaps:**

```
"According to pytest --cov output,
coverage for src/services/order_service.py is 45%.
Write tests to close missing coverage.
Especially target these lines: [line numbers]"
```

---

## 8. Effective Communication with AI

### 8.1 Directive Language

In Level 3, how you talk to AI directly determines output quality.

**Weak directive patterns:**

| Weak              | Strong                            | Why                |
| ----------------- | --------------------------------- | ------------------ |
| "Do something"    | "Write function X"                | No ambiguity       |
| "Make it better"  | "Reduce function to max 20 lines" | Measurable target  |
| "Something quick" | "Only this endpoint"              | Scope is clear     |
| "You know"        | "Use existing auth pattern"       | Explicit reference |

### 8.2 Adding Constraints

Adding constraints to every task significantly improves output quality:

```
"Write create_order function.
Constraints:
- Modify only src/services/order_service.py
- Use existing Order model; do not create a new one
- Accept database session as a parameter; do not use global state
- Raise OrderCreationError on failure"
```

### 8.3 Clarifying Expectations

If AI doesn't know what to produce, it produces randomly. State expectations clearly:

```
"When this task is complete, I expect to see:
1. create_order function inside src/services/order_service.py
2. Unit tests for this function in tests/unit/test_order_service.py
3. When I run pytest, all tests including the new ones pass

Do not mark this task complete until all are satisfied."
```

### 8.4 Iterative Improvement

The first output may not be perfect. You can refine iteratively, but each iteration should use a clear directive:

```
# First generation
"Write validate_email function"

# After first review
"Good, but there are two issues:
1. It rejects domains with Turkish characters — fix this
2. Missing edge case in tests: email with whitespace — add it"

# After second review
"Fixes look correct. Now integrate this function into
the register endpoint in user_service.py."
```

---

## 9. Level 3 Pitfalls

Most developers moving into Level 3 fall into the same traps. Knowing them early saves time and energy.

### 9.1 Pitfall: Sliding Back to Level 2

**Symptom:** AI generates something, you say "no, it should be like this," then write it yourself.

**Why it happens:** For a quick fix, writing it yourself feels easier than instructing AI.

**Result:** You lose all Level 3 efficiency. AI generates, but you both review and write.

**Fix:** Pause when you feel the urge to rewrite. Tell AI exactly what to do. It feels slower at first—this passes.

---

### 9.2 Pitfall: Review Fatigue

**Symptom:** After a while, instead of reading diffs carefully, you skim and say "looks fine."

**Why it happens:** Constant reading is mentally exhausting. When AI produces a lot, review load accumulates.

**Result:** Faulty code gets merged, and technical debt compounds over time.

**Fix:**

- Reduce task size—lower review load
- Use review tiers (see Section 4.2)
- Don't review when exhausted; pause and return with a clear mind
- Start writing tests—as coverage grows, reading load drops

---

### 9.3 Pitfall: Infinite Improvement Loop

**Symptom:** AI produces, you fix, AI regenerates, you fix again. After 10 back-and-forth cycles, still not done.

**Why it happens:** The task was not clarified enough initially. Every fix introduces new ambiguity.

**Result:** Time and cost waste. You start feeling writing alone would be faster.

**Fix:**

- Stop after 3 rounds.
- Redefine the task from scratch and clarify constraints.
- Restart.

```bash
# Drop the branch and start clean
git checkout main
git branch -D feature/problematic-branch
git checkout -b feature/restart-clean
# This time, assign with a clear directive
```

---

### 9.4 Pitfall: Context Loss

**Symptom:** AI behaves as if it "forgot" a previous decision and generates code that conflicts with prior direction.

**Why it happens:** AI context window is full. Session became too long.

**Result:** Inconsistent code. Different patterns in different parts.

**Fix:**

- Reset session: open a new window/terminal
- Write critical decisions in CLAUDE.md
- At session start, give directive: "Read CLAUDE.md"

---

### 9.5 Pitfall: Approving Without Understanding

**Symptom:** AI generates something, you don't fully understand it, but merge anyway because "tests pass."

**Why it happens:** Speed pressure. Understanding takes time.

**Result:** Over time, you become someone who does not understand critical parts of the system. When something breaks, you don't know what to do. This is not Level 4—it is falling to Level 0.

**Fix:**

```
"I want to understand this implementation.
Explain these parts:
- [Lines or blocks you don't understand]
- Why did you choose this approach?
- What would an alternative look like?"
```

Approving without understanding is the most dangerous Level 3 trap.

---

### 9.6 Pitfall: Scope Creep

**Symptom:** You ask for one thing, AI does it and changes 5 additional things too. "I added these because they might help."

**Why it happens:** Task constraints were not specified.

**Result:** Review load explodes. You lose track of what changed.

**Fix:** Add this to every task: "change only X, do not touch any other file."

---

## 10. Failure Modes and Recovery

### 10.1 Failure Mode: Stuck in a Generation Loop

**Symptom:** AI produces → doesn't work → fixes → still doesn't work → fixes again. Loop doesn't break.

**Recovery:**

```bash
# 1. Stop. Drop branch.
git checkout main
git branch -D feature/problematic

# 2. Make the problem concrete
"I'm trying to do this: [clear statement]
What has been tried so far: [briefly]
Core blocker is: [single sentence]"

# 3. Analyze root cause, do not implement yet
"Analyze the root cause. If multiple approaches exist,
list trade-offs. Do not write code yet."

# 4. Choose approach and implement
```

---

### 10.2 Failure Mode: Inconsistent Codebase

**Symptom:** Different patterns in different parts. Some areas are modern, others old style. AI used a different approach each time.

**Recovery:**

```bash
# 1. Update CLAUDE.md — define the pattern behind inconsistency
"## Preferred Patterns
Use repository pattern, not direct DB access.
Use custom exception classes for errors, not generic Exception."

# 2. Open a refactor task for inconsistent parts
"Review all functions under src/services/.
List those that do not follow repository pattern."

# 3. Fix list piece by piece
```

---

### 10.3 Failure Mode: Security Vulnerability

**Symptom:** During or after review, a security issue is found — SQL injection, hardcoded secret, unvalidated input.

**Recovery:**

```bash
# 1. Fix immediately in branch, do not merge to main
# 2. Check for similar vulnerabilities
"Scan all user inputs. List unvalidated inputs, if any."
"Scan all SQL queries. Is raw string interpolation used?"
"Scan all files for hardcoded secret/password/key values."

# 3. Add security rules to CLAUDE.md
"## Security Rules
- Always validate user input
- Always use parameterized SQL queries
- Never write secrets into files; read from .env"
```

---

### 10.4 Failure Mode: Test Suite Collapse

**Symptom:** AI changed something and previous tests broke. Running both old and new behavior becomes difficult.

**Recovery:**

```bash
# 1. Which tests are broken?
pytest --tb=short 2>&1 | grep FAILED

# 2. Give to AI
"These tests broke: [list]
Why did these tests break? What is the link to the latest change?
Fix them so tests pass — but do not change behavior."

# 3. If behavior change was intentional
"This test expectation is no longer valid because [reason].
Update the test for the new behavior."
```

---

## 11. Preparing to Transition to Level 4

### 11.1 What Level 4 Is and Why It Is Different

The gap between Level 3 and Level 4 is as large as the gap between Level 2 and Level 3. Not just tools—your role changes completely.

|                      | Level 3                          | Level 4                                             |
| -------------------- | -------------------------------- | --------------------------------------------------- |
| **Daily work**       | AI produces, you read every diff | AI produces, system validates, you inspect outcomes |
| **Validation**       | Visual review                    | Test suite + reviewer agent                         |
| **Task format**      | Directive                        | Spec file                                           |
| **Speed bottleneck** | Review capacity                  | Spec-writing quality                                |
| **Testing need**     | Useful                           | Mandatory                                           |

### 11.2 Level 4 Transition Criteria

Do not move to Level 4 until these conditions are met:

```
□ Test coverage is at 70%+
□ You trust that tests verify real behavior
  (no false positives)
□ You can determine whether a feature is correct
  from test outcomes without reading all code
□ CLAUDE.md is truly guiding the project
□ You learned to break large features into parts
□ Plan-before-build habit is established
```

Trying to apply the Level 4 guide before meeting these criteria means "merge without reading code" in a testless system. That's not Level 4—it is uncontrolled generation.

### 11.3 Preparation Steps for Level 4

**Step 1 — Raise coverage to 80%**

Measure current project coverage:

```bash
pytest --cov=src --cov-report=term-missing
```

Give coverage gaps to AI and close them. Add at least one coverage-improvement task to every sprint.

**Step 2 — Practice writing specs**

Before starting each task, write a short spec before giving directives:

```markdown
## What will be done

[1-2 sentences]

## Acceptance criteria

- [ ] [Verifiable criterion]
- [ ] [Verifiable criterion]

## Out of scope

- [What will not be done]
```

Over time, this habit reaches Level 4 spec quality.

**Step 3 — Set up reviewer agent**

Create `.claude/agents/reviewer.md` (use the template in the Level 4 guide). Start running it before every PR. Internalize BLOCKER/WARNING/INFO distinctions.

**Step 4 — Execute one task end-to-end in Level 4 mode**

Choose a small, low-risk task. Follow these steps exactly:

1. Write a spec file
2. Ask for a plan
3. Let AI implement
4. Tests pass → reviewer agent → merge if no BLOCKER

Run this loop for three tasks. By the third, it starts to feel natural.

### 11.4 Transitioning to the Level 4 Guide

The Level 4 guide is the second book in this series. It covers:

- Spec quality scoring framework (5-question system)
- Protocol for keeping CLAUDE.md alive
- Context management and session reset
- Reviewer agent configuration
- CI/CD pipeline setup
- Cost and model selection optimization
- Failure modes and recovery

**[→ Go to Level 4 Guide](../guides/level4-ai-guideline.md)**

---

## 12. Level 3 Maturity Checklist

When you satisfy these criteria, you are truly operating at Level 3:

### Tools and Setup

- [ ] Agentic AI tool is actively used (Claude Code, Cursor Agent, Windsurf)
- [ ] CLAUDE.md is added at project root and content is genuinely directive
- [ ] Git branch strategy is applied; each feature has a separate branch
- [ ] Editor is configured for effective diff viewing

### Code Generation

- [ ] Tasks are assigned at the right size (1-2 hour chunks)
- [ ] Constraints are specified in every task
- [ ] Plans are requested before major changes
- [ ] "Out-of-scope" statements are added to tasks

### Review System

- [ ] Review purpose is clear: finding issues, not just reading lines
- [ ] Review tiering is applied (quick/standard/deep)
- [ ] Review checklist is used
- [ ] No approvals without understanding

### Test Infrastructure

- [ ] Basic test setup exists (pytest or equivalent)
- [ ] Unit tests exist for current functions
- [ ] Coverage is tracked, target is 70%+
- [ ] Tests are requested for new functions (from AI)

### AI Communication

- [ ] Directive language is used (not conversational language)
- [ ] Work is reset when entering infinite fix loop
- [ ] Context-loss signals are recognized and managed
- [ ] Scope creep is detected and prevented

### Level 4 Readiness

- [ ] Test coverage is at 70%+
- [ ] Short spec-writing practice has started
- [ ] One task was attempted end-to-end in Level 4 mode
- [ ] Level 4 guide has been read

### Red Flags (You Are Still in Level 2)

- You still write most of the code yourself → assign larger tasks to AI
- You read everything with equal attention → apply review tiers
- You merge after saying "looks fine" without understanding → make understanding mandatory
- Coverage is below 30% → prioritize test infrastructure
- AI doesn't know the project at session start → update CLAUDE.md

### Red Flags (You Can Already Move to Level 4)

- You can trust passing tests without reading every diff → time for Level 4
- Writing specs feels natural → time for Level 4
- Coverage is consistently 70%+ → time for Level 4

---

## Closing Note

Level 3 is a transition level. It is not a permanent destination; it is the bridge to Level 4. Your goal is not to stay here for long—set up your test infrastructure, learn to write specs, then move on.

But don't rush. Trying to apply the Level 4 guide while tests are below 70% increases chaos, not productivity.

Doing Level 3 right means starting Level 4 right.

---

_Prepared based on Dan Shapiro's "5 Levels" framework._
_Forms a series together with the Level 4 Guide._
_Version 1.0_
