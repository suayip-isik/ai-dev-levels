# Level 4 AI-Assisted Development Guide

### Building a Production-Ready Project from Scratch with AI

> **Purpose of this guide:** To operationalize Level 4 in Dan Shapiro's framework.
> At Level 4, you don't write the code—you define what should exist.
> AI implements, the system verifies, and you only evaluate the outcome.

---

## Table of Contents

1. [Mindset: How Level 4 Thinks](#1-mindset)
2. [Project Setup](#2-project-setup)
3. [CLAUDE.md and Claude Code Configuration](#3-claudemd-and-claude-code-configuration)
4. [Test Infrastructure: Reliable Judge System](#4-test-infrastructure-reliable-judge-system)
5. [Task / Spec Writing Guide](#5-task--spec-writing-guide)
6. [Spec Quality Evaluation](#6-spec-quality-evaluation)
7. [Daily Work Rhythm and Workflow](#7-daily-work-rhythm-and-workflow)
8. [Code Review and Verification System](#8-code-review-and-verification-system)
9. [CI/CD and Automation](#9-cicd-and-automation)
10. [Context Management](#10-context-management)
11. [Failure Modes and Recovery](#11-failure-modes-and-recovery)
12. [Cost and Speed Balance](#12-cost-and-speed-balance)
13. [Level 4 Maturity Checklist](#13-level-4-maturity-checklist)

---

## 1. Mindset

Moving to Level 4 is not a technical shift; it is a mental transformation. If you don't internalize this first, tools won't help.

### Level 3 vs Level 4 Thinking

| Question                 | Level 3                   | Level 4                                |
| ------------------------ | ------------------------- | -------------------------------------- |
| "Is this correct?"       | Verify by reading code    | Do the tests pass?                     |
| "What will I implement?" | Imagine it, then write it | Write it in a spec file, give it to AI |
| "What did AI do?"        | Read every diff           | Are there anomalies?                   |
| "Is the feature done?"   | "I think it's done"       | Is Definition of Done satisfied?       |
| When starting work       | Open editor, start coding | Open task file, update priorities      |
| When AI is wrong         | "AI is incompetent"       | "The spec wasn't clear enough"         |

### Core Principle: Define the Bottleneck

At Level 3, the bottleneck is the **human writing**.
At Level 4, the bottleneck is **spec clarity**.

If AI produced the wrong thing, there is only one meaning: the spec was not clear enough.
Look for the error in the spec, not in AI.

### The Three Pillars of Level 4

```
┌─────────────────────────────────────────┐
│            LEVEL 4 EQUATION             │
│                                         │
│   Clear Spec  +  Test System  =  Trust  │
│                                         │
│   Level 4 is impossible without trust.  │
│   Otherwise, you keep reading code.     │
└─────────────────────────────────────────┘
```

---

## 2. Project Setup

### 2.1 Directory Structure

For Level 4, the directory structure must be organized so AI can navigate it. AI understanding "what is where" is a prerequisite for good output.

```
project-root/
├── .claude/                    # Claude Code configuration
│   ├── agents/                 # Sub-agent definitions
│   │   └── reviewer.md         # Code reviewer agent
│   ├── commands/               # Slash commands
│   │   ├── ship.md             # Commit + PR preparation
│   │   ├── task.md             # Create new task
│   │   └── review.md           # Review trigger
│   └── skills/                 # Reusable instructions
│       ├── testing.md          # Test writing rules
│       └── conventions.md      # Code standards
│
├── docs/
│   ├── architecture.md         # System architecture (for AI to read)
│   ├── decisions/              # ADR - Architecture Decision Records
│   │   └── 001-database.md
│   └── api/                    # API documentation
│
├── tasks/                      # All task/spec files
│   ├── active/                 # Currently in progress
│   ├── backlog/                # Upcoming
│   └── done/                   # Completed (keep for reference)
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── src/                        # Application code
├── CLAUDE.md                   # Main AI directive
└── README.md
```

### 2.2 Git Strategy

At Level 4, every feature lives in its own branch. This is critical for AI to work safely.

```bash
# Branch naming convention
feature/SHORT-DESCRIPTION
fix/BUG-SHORT-DESCRIPTION
chore/SHORT-DESCRIPTION

# Examples
feature/user-registration-flow
fix/payment-validation-error
chore/increase-test-coverage
```

**Branch rule:** Do not push directly to `main`. Every change must come through a branch and PR—including AI-generated changes.

### 2.3 Environment Configuration

Always keep `.env.example` up to date. If AI adds a new environment variable, explicitly include updating it in the spec.

```bash
# .env.example — all variables should be documented
DATABASE_URL=          # PostgreSQL connection string
SECRET_KEY=            # For JWT signing, minimum 32 characters
DEBUG=false            # Must definitely be false in production
LOG_LEVEL=info         # debug | info | warning | error
```

### 2.4 Linting and Formatting

Set linting and formatting rules once when starting the project, then stop thinking about them. AI will automatically comply with these rules.

**Python example:**

```toml
# pyproject.toml
[tool.ruff]
line-length = 88
select = ["E", "F", "I", "N", "UP"]

[tool.mypy]
strict = true
ignore_missing_imports = true
```

**Universal rule:** If there are lint errors in CI, the branch does not merge. Set this rule from day one and never loosen it.

---

## 3. CLAUDE.md and Claude Code Configuration

CLAUDE.md is the main directive file that AI reads every time it opens the project. Writing it well is more critical than writing any single spec—because it affects every session.

### 3.1 CLAUDE.md Template

```markdown
# [Project Name] — Claude Directive

## What the Project Is

[2-3 sentences. What it does, who it serves, what problem it solves.]

## Technology Stack

- Backend: [...]
- Database: [...]
- Test: [...]
- CI: [...]

## Architectural Decisions

- [Important decision 1 and rationale]
- [Important decision 2 and rationale]

## Code Standards

- Function names: snake_case (Python) / camelCase (JS)
- Every public function must have a docstring
- Do not use magic numbers; define constants
- [Stack-specific rules]

## Test Rules — CRITICAL

- Unit tests are mandatory for every new function
- Integration tests are mandatory for every new endpoint
- Test coverage cannot drop below 80%
- Test naming: test*[what_is_tested]*[condition]\_[expected_result]

## Definition of Done — For Every Task

A task is not complete until these conditions are met:

- [ ] All tests pass
- [ ] No lint errors
- [ ] `.env.example` updated (if new variables were added)
- [ ] `docs/` updated (if new endpoint/behavior was added)
- [ ] No TODO or print/console.log left behind

## File Change Restrictions

Never change these files without asking first:

- database migration files
- `.env` (only update `.env.example`)
- CI/CD pipeline files

## In Case of Uncertainty

If you are not sure about something, do not implement it. Explain and ask.
Do not leave broken behavior with "maybe it will be fixed later."
```

### 3.2 Sub-Agent: Code Reviewer

The `.claude/agents/reviewer.md` file enables AI to evaluate generated code with an independent perspective.

```markdown
# Code Reviewer Agent

You are the senior code reviewer of this project.

## Your Task

Review the provided code change according to the criteria below and
report each finding in this format:

[LEVEL] File:line — Description

Levels:

- BLOCKER: Cannot be merged. Security vulnerability, data loss risk, no tests.
- WARNING: Mergeable but should be fixed. Technical debt, readability.
- INFO: Suggestion. Not mandatory.

## Review Criteria

1. Test coverage: Is new code tested?
2. Error handling: Are error states handled?
3. Security: User data, SQL injection, auth control
4. Performance: Unnecessary N+1 queries, infinite loop risk
5. Convention: Are CLAUDE.md rules followed?

## Output Format

BLOCKER count: X
WARNING count: X
INFO count: X

[Detailed list]

If no BLOCKER: "✅ Ready to merge"
If BLOCKER exists: "🚫 Cannot merge, X blocker(s) found"
```

### 3.3 Slash Commands

**`.claude/commands/ship.md`** — Run when a task is complete:

```markdown
# /ship command

Perform these steps in order:

1. Get `git diff main` output
2. Analyze the changes
3. Write a commit message in Conventional Commits format:
   - feat: new feature
   - fix: bug fix
   - test: test addition/update
   - docs: documentation
   - chore: tool/config change
4. Suggest the commit message and ask for approval
5. After approval, create the commit
6. Show the GitHub CLI command to open a PR

Commit message template:
<type>(<scope>): <short description>

<detailed list of changes>

Closes: <task file name>
```

**`.claude/commands/task.md`** — Run when starting a new task:

```markdown
# /task command

Usage: /task [briefly describe what you want to do]

Do the following:

1. Create a new .md file in tasks/active/
2. File name: YYYY-MM-DD-short-description.md
3. Fill in this template:
   - Goal: [what will be done]
   - Context: [why it is being done, what problem it solves]
   - Acceptance criteria: [when it is considered complete]
   - Definition of Done checklist
   - Affected files: [estimate]
   - Risks: [what could go wrong]
4. Show the file and ask for approval
5. Start implementation after approval
```

---

## 4. Test Infrastructure: Reliable Judge System

The test infrastructure is the heart of Level 4. Tests free you from asking, "Is this correct?"

**Testing philosophy:** You write tests for AI, not for yourself. Tests must be reliable so you can approve AI-generated code without reading every line.

### 4.1 Test Pyramid

```
        ┌───────┐
        │  E2E  │  Few in number, slow, critical flows
        └───────┘
       ┌─────────┐
       │Integr.  │  Medium count, API + DB interaction
       └─────────┘
      ┌───────────┐
      │   Unit    │  High count, fast, isolated functions
      └───────────┘
```

### 4.2 Writing Unit Tests (Python example)

Unit tests verify the behavior of a single function. Mock external dependencies (DB, API, file system).

```python
# src/services/user_service.py
def calculate_discount(user_tier: str, price: float) -> float:
    """Calculate discount by user tier."""
    rates = {"bronze": 0.05, "silver": 0.10, "gold": 0.20}
    rate = rates.get(user_tier, 0)
    return price * (1 - rate)
```

```python
# tests/unit/test_user_service.py
import pytest
from src.services.user_service import calculate_discount

class TestCalculateDiscount:
    # Naming: test_[what]_[condition]_[expected]

    def test_calculate_discount_gold_tier_returns_20_percent(self):
        result = calculate_discount("gold", 100.0)
        assert result == 80.0

    def test_calculate_discount_unknown_tier_returns_no_discount(self):
        result = calculate_discount("platinum", 100.0)
        assert result == 100.0

    def test_calculate_discount_zero_price_returns_zero(self):
        result = calculate_discount("gold", 0.0)
        assert result == 0.0

    @pytest.mark.parametrize("tier,price,expected", [
        ("bronze", 100.0, 95.0),
        ("silver", 200.0, 180.0),
        ("gold", 50.0, 40.0),
    ])
    def test_calculate_discount_all_tiers(self, tier, price, expected):
        assert calculate_discount(tier, price) == expected
```

**Add to CLAUDE.md:** "When writing unit tests, always include happy path, edge case, and error case coverage."

### 4.3 Writing Integration Tests

Integration tests verify that multiple layers (API endpoint → service → DB) work correctly together.

```python
# tests/integration/test_user_api.py
import pytest
from httpx import AsyncClient
from src.main import app

@pytest.fixture
async def client():
    async with AsyncClient(app=app, base_url="http://test") as c:
        yield c

@pytest.fixture(autouse=True)
async def clean_db():
    yield
    await db.execute("DELETE FROM users WHERE email LIKE '%@test.com'")

class TestUserRegistration:
    async def test_register_valid_user_returns_201(self, client):
        response = await client.post("/api/users/register", json={
            "email": "test@test.com",
            "password": "SecurePass123!"
        })
        assert response.status_code == 201
        assert "id" in response.json()

    async def test_register_duplicate_email_returns_409(self, client):
        payload = {"email": "dupe@test.com", "password": "Pass123!"}
        await client.post("/api/users/register", json=payload)
        response = await client.post("/api/users/register", json=payload)
        assert response.status_code == 409

    async def test_register_invalid_email_returns_422(self, client):
        response = await client.post("/api/users/register", json={
            "email": "invalid-email",
            "password": "Pass123!"
        })
        assert response.status_code == 422
```

### 4.4 Coverage Configuration

```toml
# pyproject.toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
addopts = "--cov=src --cov-report=term-missing --cov-fail-under=80"

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "if __name__ == .__main__.:",
    "raise NotImplementedError",
]
```

**Coverage threshold:** 80% minimum. This is automatically enforced in CI. If it drops below threshold, the pipeline stops.

### 4.5 Preventing False-Positive Tests

Tests pass but behavior is wrong—this is the most dangerous Level 4 trap. The basis of trust in tests is that they truly measure something.

**Detecting a false-positive test:**

```python
# ❌ Bad test — always passes, tests nothing
def test_create_user():
    user = create_user("test@test.com", "pass")
    assert user is not None  # Passes as long as it isn't None

# ✅ Good test — verifies behavior specifically
def test_create_user_stores_hashed_password():
    user = create_user("test@test.com", "plaintext_pass")
    assert user.password != "plaintext_pass"          # plaintext not stored
    assert len(user.password) == 60                   # bcrypt hash length
    assert user.password.startswith("$2b$")           # bcrypt format
```

**Rule:** Every test must contain at least one `assert`, and that assert must be able to fail. A test that cannot fail is not a test.

**To verify test robustness:** When you write a new test, temporarily break the implementation and check whether the test fails. If it does not fail, the test is written incorrectly.

```bash
# Break the implementation, run the test, it should fail
# Then fix the implementation, test should pass again
# This cycle proves the test is truly working
```

### 4.6 Having AI Write Tests

State this in CLAUDE.md:

> "When implementing a new function or endpoint, also write the corresponding test file under tests/. Write the test first, then the implementation. Every test must include: happy path + at least one edge case + one error case."

A test-first approach is a strong constraint for AI—AI first understands what is expected from tests, then writes code that satisfies those expectations.

---

## 5. Task / Spec Writing Guide

Spec writing is the most critical skill at Level 4. Bad spec = bad output. Good spec = directly working code.

### 5.1 Task File Template

```markdown
# Task: [Title]

**Date:** YYYY-MM-DD
**Priority:** High / Medium / Low
**Estimated duration:** [your estimate]

---

## Goal

[One paragraph. What will be done and why.]

## Context

[Background AI needs to know. Which files will be affected?
Where does this fit in the current system? What dependencies exist?]

## Acceptance Criteria

This task is considered complete when these conditions are met:

- [ ] [Measurable criterion 1]
- [ ] [Measurable criterion 2]
- [ ] [Measurable criterion 3]

## Definition of Done

- [ ] All tests pass (CI green)
- [ ] No lint errors
- [ ] Unit tests written for new functions
- [ ] Integration tests written for new endpoints
- [ ] .env.example updated (if needed)
- [ ] docs/api updated (if needed)
- [ ] No TODO or debug prints left

## Out of Scope

[Write what will NOT be done in this task. This is critical—
AI will scope creep; you must draw the boundary.]

## Risks and Considerations

- [Risk 1]: [How it will be managed]
- [Risk 2]: [How it will be managed]

## Technical Notes

[Preferred approach, library to use,
patterns to avoid (if any). Leave blank if none—give AI space.]
```

### 5.2 Good vs Bad Spec Comparison

**❌ Bad Spec:**

```
Add user login system.
```

**✅ Good Spec:**

```markdown
## Goal

Implement a user login endpoint with email + password.
On successful login, return JWT access token (15m) and refresh token (7 days).

## Acceptance Criteria

- [ ] POST /api/auth/login endpoint works
- [ ] Valid credentials → 200 + {access_token, refresh_token}
- [ ] Invalid password → 401 + {"error": "invalid_credentials"}
- [ ] Non-existent email → 401 (same error message, prevent enumeration)
- [ ] 5 failed attempts → 429, 15-minute lockout
- [ ] access_token payload contains user_id and email

## Out of Scope

- Social login (Google, GitHub) is not in this task
- Password reset is not in this task
- Remember me feature is not in this task
```

### 5.3 Breaking Down Large Features

Do not give a large feature as a single task. Split it:

```
❌ Task: Add payment system

✅ Decomposed:
Task 01: Set up Stripe webhook endpoint
Task 02: Payment intent creation service
Task 03: Successful payment event handler
Task 04: Failed payment retry logic
Task 05: Payment history listing endpoint
```

**Rule:** If a task will take longer than 4 hours (not AI time, including your review time), split it.

---

## 6. Spec Quality Evaluation

Writing specs is a skill. If AI generated something wrong, there is usually a gap in the spec. This section helps you evaluate your spec before sending it to AI.

### 6.1 Spec Quality Scoring Framework

Before sending any spec, ask these 5 questions. Each "yes" is 1 point:

| Question                                | Explanation                                                     |
| --------------------------------------- | --------------------------------------------------------------- |
| **1. Is "done" measurable?**            | Acceptance criteria exist, and each is pass/fail verifiable     |
| **2. Is the scope boundary clear?**     | The "Out of Scope" section has at least 2 items                 |
| **3. Are error cases defined?**         | Not only happy path; invalid input and edge cases are specified |
| **4. Is context sufficient?**           | AI can start knowing affected files and dependencies            |
| **5. Is there no technical ambiguity?** | No open-ended terms (like "properly", "if needed", "etc.")      |

**Score interpretation:**

- 5/5 → Send
- 3-4/5 → Fix missing points, then send
- 0-2/5 → Rewrite the spec

### 6.2 Dangerous Expressions in Specs

If these expressions appear in a spec, AI will misunderstand:

| ❌ Dangerous phrase           | ✅ Write this instead                          |
| ----------------------------- | ---------------------------------------------- |
| "handle appropriately"        | "return 404 and write to log"                  |
| "add validation if needed"    | "validate email format, return 422 if invalid" |
| "do something simple"         | "single function, max 20 lines"                |
| "similar to current approach" | explicitly reference the relevant file         |
| "etc.", "things like that"    | provide the full list                          |
| "good performance"            | "< 200ms response time"                        |

### 6.3 Post-Spec Check: Ask for a Plan

After sending the spec to AI, add one step before implementation begins:

```
Implement the task in tasks/active/2024-01-15-login.md.
First list your implementation plan for me. Do not write code until I approve.
```

You detect whether AI misunderstood the plan before seeing any code. This step prevents a long implementation from going completely in the wrong direction.

**When reviewing the plan, check:**

- Is every acceptance criterion covered in the plan?
- Did anything you marked out-of-scope enter the plan?
- Will it touch any file you did not expect?

If there is a problem in the plan, fix the spec—not the code. Then ask for the plan again.

### 6.4 Spec Retrospective

For every completed task, add this to the `tasks/done/` file:

```markdown
## Spec Retrospective

- Spec quality score: X/5
- Did AI understand the plan correctly on first attempt? Yes / No
- Which part was misunderstood? [if any]
- Which spec expression turned out ambiguous? [if any]
- Note for the next similar task: [if any]
```

This log improves your spec-writing quality over time and shows which types of ambiguity appear in which types of tasks.

---

## 7. Daily Work Rhythm and Workflow

### 7.1 Daily Routine

**Morning (15 min):**

```
1. Check tasks/active/
2. Update priorities
3. Pick today's task
4. Open the task file, check spec quality score
5. Start Claude Code, give the directive to read CLAUDE.md
```

**Task execution:**

```
1. Give AI the task file using /task command
2. Wait for AI to propose the plan
3. Read the plan — not the code (verify if logic is sound)
4. Approve
5. While AI is implementing, work on something else
6. Wait for test results
7. Run reviewer agent
8. If no BLOCKER, run /ship
```

**Evening (10 min):**

```
1. tasks/active → tasks/done (move completed ones)
2. Fill out spec retrospective
3. Add new findings to backlog
4. Prioritize tomorrow's work
```

### 7.2 Feature Development Flow

```
[Idea / Request]
       │
       ▼
[/task → Write spec]
       │
       ▼
[Spec quality score: 5/5?]
    ┌──┴──┐
   Yes   No
    │      │
    ▼      ▼
[Ask for plan] [Fix spec]
    │
[Approve plan]
    │
    ▼
[AI implements]
    │
    ▼
[Tests run automatically]
    │
 ┌──┴──┐
Pass  Fail
 │      │
 ▼      ▼
[/review] [AI fixes]
 │
┌──┴──┐
Clean BLOCKER
 │      │
 ▼      ▼
[/ship] [AI fixes]
```

### 7.3 Tasking Language for AI

At Level 4, you don't write to AI conversationally; you write as directives.

**❌ Level 2 language:**

```
Hmm, maybe we can add a validation here?
Or should we maybe try something like this?
```

**✅ Level 4 language:**

```
Implement the task in tasks/active/2024-01-15-email-validation.md.
First present the plan, get approval, then write code.
Write tests for every new function. Follow Definition of Done.
```

### 7.4 Parallel Work

Level 4's power: while AI works, you can do other things.

```
09:00 — Give Task A to AI
09:05 — Grab coffee, check your emails
09:45 — Check whether tests passed
09:50 — Run reviewer, if no BLOCKER open PR
10:00 — Give Task B to AI
10:05 — Review Task A's PR (if another reviewer exists)
...
```

---

## 8. Code Review and Verification System

At Level 4, instead of "read every line," you do "anomaly hunting."

### 8.1 Three-Layer Verification

```
Layer 1: Automatic (every commit)
  → Lint, format checks
  → Unit tests
  → Integration tests
  → Coverage checks

Layer 2: AI Reviewer (every PR)
  → Run reviewer agent
  → Any BLOCKER?

Layer 3: Human (only BLOCKER or critical change)
  → Security-critical areas
  → DB migration
  → Architecture decision changes
```

### 8.2 Running the Reviewer Agent

```bash
# In Claude Code
/review
```

If reviewer agent returns BLOCKER: tell AI to fix it, and add why it was a BLOCKER into the spec (context for the next similar task).

### 8.3 When You Read It Yourself

At Level 4, you don't stop reading code entirely—but your purpose changes.

**Read code yourself when:**

- Reviewer found a BLOCKER (to understand why)
- Migration files
- Auth and security-critical code
- A newly introduced external dependency for the first time

**Do not read code when:**

- Tests pass
- Reviewer says "✅ Ready to merge"
- Routine feature implementation

### 8.4 Verification Log

When each task is completed, add this to the `tasks/done/` file:

```markdown
## Verification Result

- Tests: ✅ 24/24 pass
- Coverage: ✅ 84%
- Reviewer: ✅ 0 BLOCKER, 2 WARNING (accepted)
- Manual review: Not needed
```

---

## 9. CI/CD and Automation

### 9.1 GitHub Actions Pipeline

A pipeline that runs automatically on every PR. Set this up once, then stop thinking about it.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: testpass
          POSTGRES_DB: testdb
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: pip install -e ".[dev]"

      - name: Lint
        run: ruff check .

      - name: Type check
        run: mypy src/

      - name: Test
        run: pytest --cov=src --cov-fail-under=80
        env:
          DATABASE_URL: postgresql://postgres:testpass@localhost/testdb

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

### 9.2 Pre-commit Hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.0
    hooks:
      - id: ruff
      - id: ruff-format

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: detect-private-key
```

```bash
# Install once
pre-commit install
```

### 9.3 PR Template

```markdown
# .github/pull_request_template.md

## Change Summary

[What was done, why it was done]

## Task Reference

Closes: [task file name]

## Tested

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Coverage above 80%

## Definition of Done

- [ ] Lint clean
- [ ] .env.example updated (if needed)
- [ ] Docs updated (if needed)
- [ ] No TODO or debug lines

## Reviewer Output

BLOCKER: 0 | WARNING: 0
```

---

## 10. Context Management

AI has no memory. Every session starts from zero. This is the most commonly overlooked technical reality of Level 4. If context management is weak, AI makes inconsistent decisions, writes new code without prior decisions, and produces conflicting implementations.

### 10.1 Establish Context at Session Start

In every new Claude Code session, follow this order:

```
1. Read CLAUDE.md: "Read CLAUDE.md and understand the project"
2. Show active tasks: "Look at tasks/active/, what's there today?"
3. Add relevant context: "This task is related to src/services/user_service.py,
   read that file first"
4. Then assign the task
```

If these 4 steps are skipped, AI starts implementing without knowing the current project state.

### 10.2 Keep CLAUDE.md Alive

CLAUDE.md must be updated as the project grows. Every major decision should be reflected in CLAUDE.md.

**When to update:**

| Event                            | Add to CLAUDE.md                       |
| -------------------------------- | -------------------------------------- |
| New external service integration | Service name, purpose, constraints     |
| Architecture decision change     | Decision and rationale                 |
| Recurring AI mistake             | "When doing X, do not do Y, because Z" |
| New file/folder standard         | Where what should go                   |
| Performance constraint           | Threshold values                       |

**Sign of bad CLAUDE.md:** Written 3 months ago and never updated. As project grows, CLAUDE.md should also grow.

### 10.3 Context Refresh in Long Sessions

As Claude Code sessions grow longer, AI's context window fills up and older info falls out. To prevent this:

**Symptom:** AI starts acting as if it "doesn't know" previously discussed information, or writes code that contradicts earlier decisions.

**Solution — reset the session periodically:**

```
Start a new session.
"Read CLAUDE.md. Read tasks/done/last-5-task/*.md.
Understand where we are now, then continue with tasks/active/current-task.md."
```

**Practical rule:** If more than 3 major tasks are completed in one session, or the session has been running longer than 2 hours, consider opening a new session.

### 10.4 Task-Specific Context Files

For complex tasks, write a context file next to the task file:

```markdown
# tasks/active/2024-01-15-payment-system-context.md

## Files Related to This Task

- src/services/payment_service.py — current empty service
- src/models/order.py — Order model, no payment fields yet
- tests/integration/test_payment_api.py — not yet created, will be created

## Past Decisions

- Stripe selected (see: docs/decisions/003-payment-provider.md)
- No separate service for webhooks; it will stay in payment_service

## Caution: Do Not Change

- src/models/user.py — unrelated to payments, do not touch
- migrations/ — don't write migrations; I will write them
```

Provide this file together with the task file to AI: it shortens context setup time and eliminates the risk of touching wrong files.

### 10.5 ADR: Make Decisions Persistent

Architecture Decision Record (ADR) stores the answer to "why did we do it this way?" AI doesn't have to ask the same question again in a new session.

```markdown
# docs/decisions/003-payment-provider.md

## Decision: Stripe will be used

**Date:** 2024-01-10
**Status:** Accepted

### Context

A payment provider needed to be chosen.
Alternatives: Stripe, iyzico, PayTR

### Decision

Stripe was selected.

### Rationale

- Most mature webhook infrastructure
- Realistic test mode
- Legally usable in Turkey
- Most comprehensive documentation

### Consequences

- Exchange-rate management will be required for EUR/USD-based transactions
- If migration to iyzico is required, payment_service abstraction makes it easier
```

**Rule:** When you make a decision, write it in an ADR file and add a reference to it in CLAUDE.md under "Architectural Decisions."

---

## 11. Failure Modes and Recovery

Level 4 attempts usually fail for the same few reasons. This section helps you recognize those reasons in advance and recover quickly.

### 11.1 Failure Mode 1: AI Context Loss

**Symptoms:**

- AI says "I don't know" something discussed earlier
- It generates implementations that contradict prior decisions
- It rewrites an existing function

**Root cause:** Session got too long; context window filled up.

**Recovery:**

```
1. Close the session
2. Open a new session
3. Give this directive: "Read CLAUDE.md. Read the last 3 tasks in tasks/done/.
    Understand where we are now."
4. Then continue
```

**Prevention:** Reset session every 2-3 major tasks. Keep CLAUDE.md updated.

---

### 11.2 Failure Mode 2: Spec Scope Creep

**Symptoms:**

- AI implemented things you marked out-of-scope
- Far more files changed than expected
- Message like: "I also added this; I thought it would be useful"

**Root cause:** Out-of-scope section in spec is missing or insufficient.

**Recovery:**

```
1. Use git diff to see what changed
2. Revert unwanted files: git checkout -- file.py
3. Add or expand "Out of Scope" section in spec
4. Re-issue: "Only satisfy these acceptance criteria: [list]"
```

**Prevention:** "Out of Scope" section is mandatory in every spec. Lines like "X is not in this task" significantly reduce scope creep.

---

### 11.3 Failure Mode 3: False-Positive Test Suite

**Symptoms:**

- Tests pass but there is clearly wrong behavior in the app
- AI-generated tests are testing AI-generated code (circular testing)
- Every new test added to suite passes immediately; nothing fails

**Root cause:** Tests validate implementation internals, not behavior.

**Recovery:**

```
1. Take the suspicious test
2. Manually make the asserted value wrong
3. Run the test — it must fail
4. If it doesn't fail, the test is meaningless — delete and rewrite
```

**Prevention:** Add this to CLAUDE.md:

> "After writing a test, temporarily break the implementation and verify the test fails. A non-failing test is unacceptable."

---

### 11.4 Failure Mode 4: Definition of Done Drift

**Symptoms:**

- "Almost done, only tests missing" keeps repeating
- DoD items are postponed with "I'll finish later"
- Technical debt accumulates quickly

**Root cause:** DoD is treated like an optional checklist, not a real gate.

**Recovery:**

```
1. List accumulated DoD debt
2. Open one chore task for each item
3. Add to backlog, prioritize
4. Add DoD checks to CI pipeline (where possible)
```

**Prevention:** DoD should be part of CI pipeline. Automatic checks like coverage and lint requirements prevent DoD from becoming "optional."

---

### 11.5 Failure Mode 5: Over-Dependence Trap

**Symptoms:**

- You became unable to do anything without AI
- You don't understand AI-generated code at all
- You don't know what to do when things go wrong

**Root cause:** The understanding step was skipped. Level 4 does not say "don't read code"; it says "change why you read code."

**Recovery:**

```
1. For one week, do only the planning phase yourself for every task
2. Read reviewer BLOCKER findings yourself until you understand the "why"
   behind AI implementations
3. Write critical system parts (auth, payments, data layer) once yourself
   purely for understanding
```

**Prevention:** The Level 4 goal is not losing understanding; it is shifting reading purpose from "is this correct?" to "is there an anomaly?" Core understanding must always be preserved.

---

## 12. Cost and Speed Balance

At Level 4, every API call has a cost. Model selection and workflow design directly affect this cost. A smartly designed system produces the same quality output at much lower cost.

### 12.1 Model Hierarchy and Usage Scenarios

Using the strongest model for every task is both slow and expensive. Choose model by task complexity:

| Model                 | When to Use                                                                      | Avoid                                        |
| --------------------- | -------------------------------------------------------------------------------- | -------------------------------------------- |
| **claude-opus-4-5**   | Architecture decisions, complex refactors, clarifying ambiguous specs            | Routine feature implementation, test writing |
| **claude-sonnet-4-6** | Standard feature implementation, integration test writing                        | Unnecessary cost for simple tasks            |
| **claude-haiku-4-5**  | Code review (reviewer agent), lint explanation, commit message, simple unit test | Complex architecture decisions               |

**Practical rule:** Always run reviewer agent with Haiku. You will run dozens of PR reviews per day—this cost difference becomes significant over time.

### 12.2 Behaviors That Increase Cost

These behaviors both slow you down and increase cost:

**❌ Implementing in chat mode:**

```
"What if we add this?"
"Hmm, what about this approach?"
"Actually maybe this method is better..."
```

Each back-and-forth consumes tokens. Write spec first, then send once.

**❌ Starting with an ambiguous spec:**
Ambiguous spec → AI misunderstands → You correct → AI rewrites.
This loop is the most expensive scenario in both time and cost.

**❌ Very large task:**
Trying to write the entire payment system in one run means long context → high cost and more errors.

**✅ Instead:**

- Write the spec first, then send (single run)
- Split large tasks (smaller context = lower cost)
- Use slash commands for repetitive tasks

### 12.3 Speed Optimization

At Level 4, speed is determined not by AI, but by you and system design.

**Speed killers and solutions:**

| Slowing factor                                          | Solution                                                     |
| ------------------------------------------------------- | ------------------------------------------------------------ |
| Re-explaining context in every session                  | Keep CLAUDE.md up to date                                    |
| Waiting without approving the plan                      | Read plan asynchronously — do something else while AI works  |
| Fixing reviewer BLOCKERs one by one                     | List all BLOCKERs and ask for one-pass fixes                 |
| Debugging test failures one by one                      | "List all test failures, analyze root cause first, then fix" |
| Rewriting spec from scratch for similar tasks each time | Create templates for similar tasks                           |

### 12.4 Estimated Cost per Task

Knowing approximate token consumption by operation helps optimize your workflow:

| Operation                    | Approximate Token Usage | Recommendation                   |
| ---------------------------- | ----------------------- | -------------------------------- |
| Reading CLAUDE.md            | ~500-2000               | Do once at session start         |
| Small task implementation    | ~5,000-15,000           | Use Sonnet, not Haiku            |
| Large task implementation    | ~20,000-60,000          | Split the task                   |
| Code review (reviewer agent) | ~3,000-8,000            | Use Haiku                        |
| Test writing                 | ~4,000-12,000           | Have it done with implementation |
| Commit message               | ~500-1,500              | Use Haiku                        |

> **Note:** These values are approximate and vary by project size and code complexity. Observe real values in your own project after several tasks.

### 12.5 Cost Monitoring

As your project grows, track API costs. The signs below indicate cost is going out of control:

- Too much back-and-forth in each task → improve spec quality
- Reviewer finds BLOCKER too often → add more constraints to spec
- Sessions are too long → reset more often, write smaller tasks

---

## 13. Level 4 Maturity Checklist

You are truly at Level 4 when your project meets these criteria:

### Structural Readiness

- [ ] `.claude/` folder is set up and CLAUDE.md is populated
- [ ] CLAUDE.md has been updated at least once in the last 2 weeks
- [ ] Sub-agent reviewer is defined and uses Haiku model
- [ ] Slash commands (`/ship`, `/task`, `/review`) work
- [ ] `tasks/` folder is actively used, with retrospectives in done/
- [ ] CI pipeline works, no merge without PR
- [ ] ADR files document critical decisions

### Test Infrastructure

- [ ] Unit tests exist and run
- [ ] Integration tests exist and run against real DB
- [ ] Coverage is above 80% and enforced in CI
- [ ] Test naming standard is applied
- [ ] Tests are written for every new function/endpoint (by AI)
- [ ] Tests are verified to be fail-capable (no false positives)

### Spec Quality

- [ ] Every spec has measurable acceptance criteria
- [ ] Every spec has an "Out of Scope" section
- [ ] Specs pass 5/5 check before being sent
- [ ] Plan approval step is applied for every task
- [ ] Spec quality improves through filled retrospectives

### Workflow

- [ ] Every task becomes a spec file
- [ ] AI code passes reviewer agent before your review
- [ ] You can merge without reading code if no BLOCKER
- [ ] Daily routine is established: morning priority, evening retrospective
- [ ] Large tasks are split; no single task exceeds 4 hours

### Context Management

- [ ] CLAUDE.md read directive is given at the start of every session
- [ ] Session is reset after 2-3 major tasks
- [ ] Context file is written for complex tasks
- [ ] ADR files are referenced in CLAUDE.md

### Cost and Speed

- [ ] Reviewer agent uses Haiku model
- [ ] No chat-mode implementation; spec is sent afterward
- [ ] Token consumption per task stays at reasonable levels

### Mindset

- [ ] You say "do tests pass?" instead of "let's see what AI did"
- [ ] For incorrect output, you check spec first
- [ ] You can work on other things while AI works
- [ ] Your code-reading purpose is "anomaly check," not "is this correct?"
- [ ] Whenever AI is wrong, you look at spec first

### Red Flags (You're Still at Level 3)

- You read every diff → increase test coverage, add reviewer agent
- You intervene too often with AI → apply plan approval step
- Tests sometimes pass, sometimes fail → fix test isolation
- "I'd write this feature faster myself" → spec-writing speed will improve; this is temporary
- AI keeps going out of scope → add "Out of Scope" section to spec
- AI acts like it doesn't know the project at session start → apply context management

---

## Closing Note

You don't learn Level 4 by reading one guide; you learn it by applying the system. In the first few tasks, spec writing will feel slow, setting up reviewer will take time, and context management may feel like extra steps. This is normal.

Apply the guide once. Then look at `tasks/done/`: where BLOCKERs occurred, where specs had scope creep, and which sessions lost context. Focus on those points.

Over time, your spec-writing speed increases. Reviewer BLOCKERs decrease. Session management becomes automatic. Parallel work starts to feel natural.

The core goal does not change: when you sit at your computer in the morning, instead of writing code, **write what you want to exist.**

---

_Based on Dan Shapiro's "5 Levels" framework._
_Version 2.0 — Added spec quality, context management, failure modes, and cost balance._
