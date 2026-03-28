# Level 5 AI-Assisted Development Guide

### Dark Factory: From Business Objective to Software

> **This guide is the third and final book in Dan Shapiro's 5 Levels series.**
> It is designed to be read together with the Level 3 and Level 4 guides.
>
> **The essence of Level 5:** You are no longer a developer, and no longer a PM.
> You are the executive who defines the objective. The AI system defines the approach,
> implements, tests, validates, and ships.
> Human role: decide what should exist,
> and judge whether the outcome is correct.

---

## About This Series

| Guide                                                | Level       | Role                | Bottleneck              |
| ---------------------------------------------------- | ----------- | ------------------- | ----------------------- |
| [Level 3 Guide](../guides/level3-ai-guideline.en.md) | Level 3     | Developer → Manager | Review capacity         |
| [Level 4 Guide](../guides/level4-ai-guideline.en.md) | Level 4     | Manager → PM        | Spec clarity            |
| **This guide**                                       | **Level 5** | **PM → Executive**  | **Verification system** |

**Important warning:** Level 5 is built on top of Level 4—it does not replace it. Without the Level 4 foundation (test suite, reviewer agent, CI/CD, spec system), Level 5 is not possible. You are expected to have implemented the Level 4 guide before reading this one.

---

## Where Do You Stand at Level 5?

You are at Level 5 if:

- You write the specification, AI implements, and you only evaluate outcomes
- You never read code—tests and the verification system tell you the result
- Multiple AI agents run in parallel at the same time
- More than 80% of the product is produced by AI, and you wrote none of it
- "Human IP" is no longer the code itself, but your verification framework

You are ready to move to Level 5 if:

- Your Level 4 foundation is stable: test coverage 85%+, reviewer agent, CI/CD
- Your spec quality score is consistently 5/5
- BLOCKER rate is low: reviewer agent rarely finds BLOCKER issues
- You fully trust tests—you can say "this is correct" without reading code
- Your verification framework clearly defines what "successful" means

---

## Table of Contents

1. [Mindset: How Level 5 Thinks](#1-mindset)
2. [What Is Dark Factory](#2-what-is-dark-factory)
3. [Verification Framework: The Heart of Level 5](#3-verification-framework)
4. [Multi-Agent System Architecture](#4-multi-agent-system-architecture)
5. [From Business Objective to Spec: Executive Writing](#5-from-business-objective-to-spec)
6. [Autonomous Pipeline Design](#6-autonomous-pipeline-design)
7. [The Human Role: When to Intervene](#7-the-human-role)
8. [Quality and Trust System](#8-quality-and-trust-system)
9. [Cost, Speed, and Scale Management](#9-cost-speed-and-scale-management)
10. [Failure Modes and Recovery](#10-failure-modes-and-recovery)
11. [Level 5 Pitfalls](#11-level-5-pitfalls)
12. [Level 5 Maturity Checklist](#12-level-5-maturity-checklist)

---

## 1. Mindset

### The Core Shift from Level 4 to Level 5

At Level 4, you are a PM: you write specs, approve plans, and look at tests 12 hours later.

At Level 5, you are an executive: you decide **what should exist**. Not how it should be built.

|                            | Level 4                     | Level 5                              |
| -------------------------- | --------------------------- | ------------------------------------ |
| **Role**                   | PM — writes specs           | Executive — sets objectives          |
| **Daily work**             | Task specs + plan approvals | Business objective + result judgment |
| **Relationship with AI**   | "Implement this"            | "Achieve this objective"             |
| **Verification**           | Test pass/fail + reviewer   | Behavioral scenario system           |
| **Relationship with code** | You must read it            | You never read it                    |
| **What is IP**             | Spec files                  | Verification framework               |
| **Bottleneck**             | Spec clarity                | Verification system quality          |

### The Central Paradox of Level 5

```
┌────────────────────────────────────────────────────┐
│                LEVEL 5 PARADOX                     │
│                                                    │
│  The less code you write,                          │
│  the stronger your verification system must be.    │
│                                                    │
│  You are not losing control —                      │
│  the form of control is changing.                  │
│                                                    │
│  You are not writing code, but your responsibility │
│  to define what is correct has never been greater. │
└────────────────────────────────────────────────────┘
```

### Accepting the Role Transformation

Most developers moving to Level 5 face this internal conflict:

**"How can I trust it if I don't understand the code?"**

That question is framed incorrectly. The right question is: "How will I know the system behaves correctly?"

The answer is not in the code; it is in the behavioral verification framework. How does a user use the system? What should happen in which scenarios? When answers to these questions are tested automatically, repeatedly, and measurably, they provide stronger assurance than code-level correctness alone.

**"I lost control"**

At Level 5, the form of control changes: from line-level control to system-level control. From micromanagement to objective management. This is not loss—it is growth.

---

## 2. What Is Dark Factory

### Concept

Shapiro's "Dark Factory" metaphor comes from manufacturing: factories running with lights off because robots do not need light. Humans are not inside the factory—they only come to inspect output.

In software development, Dark Factory means:

```
Business objective (plain text)
        │
        ▼
┌─────────────────────────┐
│      AI SYSTEM          │
│                         │
│  Agent 1: Architecture  │
│  Agent 2: Implementation│
│  Agent 3: Test writing  │
│  Agent 4: Review        │
│  Agent 5: Optimization  │
└─────────────────────────┘
        │
        ▼
Verification system runs
        │
     ┌──┴──┐
   Pass   Fail
     │      │
     ▼      ▼
   Ship   AI fixes
```

The human is not inside this loop. The human designs the loop, starts it, and judges outcomes.

### Real-World Examples

In Shapiro's blog post, the **StrongDM** team is cited as having made this model operational:

- 3 engineers manage the entire software factory
- No human writes code, no human performs code review
- The system takes markdown specs, produces software, tests against behavioral scenarios, and ships
- Human role: spec approval and outcome judgment

At Anthropic, Claude Code itself was developed with a similar model: more than 80% of the codebase was produced by Claude Code.

### Difference Between Level 5 and "Vibe Coding"

Level 5 is not "vibe coding" (random AI use):

|                     | Vibe Coding           | Level 5                              |
| ------------------- | --------------------- | ------------------------------------ |
| **System**          | None                  | Structured verification framework    |
| **Testing**         | None or minimal       | Comprehensive behavioral scenarios   |
| **Repeatability**   | Different every time  | Systematic and predictable           |
| **Source of trust** | "Looks like it works" | Verification system pass             |
| **Error recovery**  | Manual                | Automatic retry + rollback           |
| **IP**              | Code                  | Verification framework + spec system |

---

## 3. Verification Framework

The verification framework is the heart of Level 5. In Level 4, tests answered "is the code correct?" In Level 5, the verification system answers "is the system behaving correctly?"

This difference is critical: unit/integration tests validate implementation; behavioral scenarios validate business objectives.

### 3.1 Three-Layer Verification

```
Layer 1: Technical Verification (inherited from Level 4)
  → Unit tests (is the code correct?)
  → Integration tests (do systems work together?)
  → Coverage check (85%+)
  → Lint and type check

Layer 2: Behavioral Verification (specific to Level 5)
  → User scenarios (happy path)
  → User scenarios (error cases)
  → Business rule validation
  → Regression scenarios

Layer 3: Business Objective Verification (specific to Level 5)
  → KPI checks
  → Performance thresholds
  → Security requirements
  → Compliance checks
```

### 3.2 Behavioral Scenario Format

Behavioral scenarios are not technical tests—they are written in business language and require no code knowledge.

```gherkin
# tests/behavioral/user_registration.feature

Feature: User Registration

  Scenario: Successful registration
    Given Visitor is on the registration form
    When they register with email "test@example.com" and a strong password
    Then User can sign in to the system
    And Welcome email is sent
    And User is redirected to the dashboard

  Scenario: Registration with duplicate email
    Given "existing@example.com" is already registered in the system
    When registration is attempted with the same email
    Then message "This email address is already registered" is displayed
    And User remains on the registration page
    And No new user account is created

  Scenario: Registration with weak password
    Given Visitor is on the registration form
    When registration is attempted with password "123"
    Then message "Password must be at least 8 characters" is displayed
    And User account is not created
```

**Power of this format:** Scenarios are written in business language. AI generates both implementation and tests that pass these scenarios. If scenarios pass, the system behavior is correct—you do not need to read code.

### 3.3 Scenario System Setup

```python
# For Python: pytest-bdd or behave
pip install pytest-bdd

# For JavaScript: cucumber
npm install @cucumber/cucumber
```

**Add to CLAUDE.md:**

```markdown
## Behavioral Verification — CRITICAL

For every new feature, a .feature file
must be created under tests/behavioral/.

Write the feature file first, then implementation.
Feature scenarios must be in business language — no technical detail.
No feature is shipped until all scenarios pass.
```

### 3.4 Business Objective Verification

Beyond technical tests and behavioral scenarios, add checks that measure whether the business objective is truly met:

```python
# tests/business/test_kpis.py

class TestBusinessObjectives:

    def test_registration_completion_rate(self):
        """Registration completion rate must be above 85%."""
        metrics = analytics.get_funnel_metrics("registration")
        assert metrics.completion_rate >= 0.85, (
            f"Registration completion rate %{metrics.completion_rate*100:.1f} — "
            f"target 85%"
        )

    def test_api_response_time_p95(self):
        """P95 response time must be below 200ms."""
        latency = performance.measure_p95("/api/users/register")
        assert latency < 200, (
            f"P95 response time {latency}ms — target 200ms"
        )

    def test_error_rate_within_threshold(self):
        """Error rate must be below 1%."""
        error_rate = monitoring.get_error_rate(window="1h")
        assert error_rate < 0.01
```

### 3.5 Having AI Write the Verification Framework

AI can generate the verification framework too—but based on the business objective you define:

```
"Create a verification framework for the user registration system.

Business objective: users should be able to register smoothly
and access the system.

Success criteria:
- Registration completion rate 85%+
- Registration time under 30 seconds
- Email verification 90%+ delivery rate
- Security: brute-force protection is active

Produce:
1. tests/behavioral/user_registration.feature — Gherkin scenarios
2. tests/business/test_registration_kpis.py — KPI tests
3. Implementation of scenario steps

Write tests first, then implement."
```

---

## 4. Multi-Agent System Architecture

The strongest feature of Level 5 is parallel AI agents. Instead of one agent working sequentially, multiple agents execute different responsibilities simultaneously.

### 4.1 Agent Roles

Each agent has a specific responsibility:

```
┌─────────────────────────────────────────────────────┐
│                 AGENT ECOSYSTEM                    │
│                                                     │
│  ┌──────────────┐    ┌──────────────┐               │
│  │  Architect   │    │  Implementer │               │
│  │  Agent       │    │  Agent       │               │
│  │              │    │              │               │
│  │ Architecture │    │ Code creation│               │
│  │ Tech choices │    │ Test writing │               │
│  └──────┬───────┘    └──────┬───────┘               │
│         │                   │                       │
│         └─────────┬─────────┘                       │
│                   │                                 │
│          ┌────────▼────────┐                        │
│          │  Reviewer Agent │                        │
│          │                 │                        │
│          │ BLOCKER/WARNING │                        │
│          │ Security scan   │                        │
│          └────────┬────────┘                        │
│                   │                                 │
│          ┌────────▼────────┐                        │
│          │ Validator Agent │                        │
│          │                 │                        │
│          │ Scenario checks │                        │
│          │ KPI checks      │                        │
│          └────────┬────────┘                        │
│                   │                                 │
│               ┌───▼───┐                             │
│               │ Ship? │                             │
│               └───────┘                             │
└─────────────────────────────────────────────────────┘
```

### 4.2 Agent Definition Files

Each agent is defined as a separate file under `.claude/agents/`:

**`.claude/agents/architect.md`**

```markdown
# Architect Agent

You are the chief architect of this project.
Model: claude-opus-4-5 (architecture decisions require high quality)

## Your Task

Define the technical approach for the given business objective.

## Output Format

For each decision:

1. Recommended approach
2. Alternatives and why rejected
3. Risks and mitigation methods
4. Technical directive for implementer agent

## Constraints

- Do not diverge from the existing stack without clear justification
- Every decision must be written as an ADR under docs/decisions/
- Instead of saying "I don't know," research alternatives
```

**`.claude/agents/implementer.md`**

```markdown
# Implementer Agent

You are the senior developer of this project.
Model: claude-sonnet-4-6 (balanced for implementation)

## Your Task

Implement code according to architect agent directives.

## Mandatory for every implementation:

1. Write tests first (including behavioral scenarios)
2. Write implementation
3. Continue until tests pass
4. Complete the Definition of Done checklist

## Constraints

- Do not change architecture decisions on your own
- Do not go out of scope
- Implementation without tests is not accepted
```

**`.claude/agents/validator.md`**

```markdown
# Validator Agent

You are the quality assurance engineer of this project.
Model: claude-haiku-4-5 (for speed and cost)

## Your Task

Run and report all verification layers:

1. Technical verification: run pytest, report result
2. Behavioral verification: run .feature files
3. Business objective verification: run KPI tests
4. Reviewer findings: any BLOCKER?

## Output Format

STATUS: ✅ SHIP / ⚠️ CAUTION / 🚫 DO NOT SHIP

Technical: X/X tests pass, coverage XX%
Behavioral: X/X scenarios pass
Business objective: X/X KPIs met
Review: X BLOCKER, X WARNING

[Detailed findings]
```

### 4.3 Agent Orchestration Commands

**`.claude/commands/factory.md`** — Starts the entire pipeline with one command:

```markdown
# /factory command

Usage: /factory [business objective or task file]

Pipeline:

1. Run architect agent — define technical approach
2. Run implementer agent — implement code
3. Run validator agent — run all verifications
4. If validator says SHIP → run /ship command
5. If validator says DO NOT SHIP → go back to implementer, fix

Cases requiring human intervention:

- Architect cannot decide between two approaches
- Validator still says DO NOT SHIP after 3 attempts
- A new external dependency must be added
- A migration file is required
```

### 4.4 Parallel Agent Execution

You can run independent tasks in parallel:

```bash
# Terminal 1: Frontend feature
claude --agent implementer "implement tasks/active/dashboard-widget.md"

# Terminal 2: Backend feature
claude --agent implementer "implement tasks/active/api-endpoint.md"

# Terminal 3: Documentation
claude --agent implementer "update tasks/active/api-docs.md"

# While these three finish, you're working on something else
# Then run the validator
```

**Rule:** Parallel tasks must not touch mutually dependent files. If conflict exists, run sequentially.

---

## 5. From Business Objective to Spec

Spec writing at Level 5 differs from Level 4. At Level 4, you provided technical detail; at Level 5, you define the business objective and AI determines technical detail.

### 5.1 Level 4 vs Level 5 Spec Comparison

**Level 4 Spec (technical):**

```markdown
## Objective

Implement POST /api/auth/login endpoint.
Return JWT access token (15m) and refresh token (7d).

## Acceptance Criteria

- [ ] POST /api/auth/login works
- [ ] Valid credentials → 200 + {access_token, refresh_token}
- [ ] Invalid password → 401
- [ ] 5 failed attempts → 429, 15m block
```

**Level 5 Spec (business objective):**

```markdown
## Business Objective

Users should be able to sign in securely.
Sign-in flow should take less than 10 seconds.
Account security: protected against brute-force attacks.

## Success Criteria

- Legitimate user accesses the system within 3 seconds
- Wrong password attempts should not lock the account,
  but attacks should be detected and blocked
- Session security: with "remember me" option,
  user should not need to sign in again for 30 days

## Constraints

- Existing user database schema must not change
- GDPR compliant: IP logging requires explicit consent
```

**Difference:** In a Level 5 spec, technical terms like "JWT," "access token," "401," and "429" are absent. Architect agent makes those decisions.

### 5.2 Executive Spec Template

```markdown
# [Feature Name] — Business Objective Definition

**Date:** YYYY-MM-DD
**Business value:** [Why is this feature important? Which business problem does it solve?]

---

## Business Objective

[Without technical detail: what should the user be able to do,
what should they feel, what should they achieve?]

## User Scenarios

**Scenario 1: [Typical usage]**
[User does X → System becomes Y → User gains Z]

**Scenario 2: [Error case]**
[User does X → Something goes wrong → User understands Z]

**Scenario 3: [Edge case]**
[User does X → Unexpected situation → System shows behavior Z]

## Success Criteria

Measurable, in business language:

- [ ] [User behavior — "user should do X in 5 seconds"]
- [ ] [Business metric — "completion rate 80%+"]
- [ ] [Security — "sensitive data is stored encrypted"]

## Constraints and Boundaries

- [Business constraint 1: e.g., "existing users must not be affected"]
- [Legal constraint: e.g., "must comply with GDPR"]
- [Performance constraint: e.g., "existing pages must not slow down"]

## Out of Scope

- [Thing that will NOT be done in this feature 1]
- [Thing that will NOT be done in this feature 2]
```

### 5.3 Business Objective Quality Control

Level 5 version of the Level 4 spec quality scoring system (5 questions):

| Question                            | Description                                     |
| ----------------------------------- | ----------------------------------------------- |
| **1. Any technical terms present?** | If yes, remove — architect agent should decide  |
| **2. Is success measurable?**       | Not "works well," but "80%+ completion rate"    |
| **3. Are user scenarios complete?** | Happy path + error + edge case                  |
| **4. Are constraints clear?**       | Business, legal, performance constraints stated |
| **5. Is scope boundary explicit?**  | Includes a "what won't be built" list           |

**Do not start the factory pipeline without 5/5.**

---

## 6. Autonomous Pipeline Design

### 6.1 Fully Autonomous Pipeline

Level 5 goal: when a business objective is entered, the system transforms it into shippable software without human intervention.

```
[Business Objective Definition]
        │
        ▼
[Architect Agent]
  - Technical approach
  - ADR record
  - Implementer directive
        │
        ▼
[Implementer Agent]
  - Feature file (Gherkin)
  - Unit tests
  - Integration tests
  - Implementation
        │
        ▼
[Reviewer Agent]
  - BLOCKER/WARNING/INFO
  - Security scan
        │
     ┌──┴──┐
   Clean  BLOCKER
     │      │
     ▼      ▼
[Validator]  [Implementer fixes]
  - All tests
  - Scenarios
  - KPIs
     │
  ┌──┴──┐
Pass  Fail
  │     │
  ▼     ▼
[/ship] [Implementer fixes]
          (max 3 attempts)
               │
             Still fail
               │
               ▼
        [Human intervention]
```

### 6.2 Pipeline Configuration

**`.claude/pipeline.md`** — Defines factory pipeline behavior:

```markdown
# Factory Pipeline Configuration

## Retry Policy

- Reviewer BLOCKER: max 3 automatic fix attempts
- Validator fail: max 3 automatic fix attempts
- After 3 attempts: human intervention required

## Cases Requiring Human Intervention

In the following situations, pipeline stops and waits for human decision:

- [ ] Adding a new external dependency
- [ ] Migration file requirement
- [ ] Decision between two architecture approaches
- [ ] Security-critical change (auth, payment, PII)
- [ ] API breaking change

## Parallel Execution Rules

- Tasks touching the same file run sequentially
- Independent modules can run in parallel
- Conflict detection: checked with git status

## Ship Conditions

Do not ship until all are met:

- All unit/integration tests pass
- All behavioral scenarios pass
- KPI tests pass
- Reviewer: 0 BLOCKER
- Coverage 85%+
```

### 6.3 CI/CD Integration

At Level 5, CI/CD is the extended version of Level 4:

```yaml
# .github/workflows/factory-ci.yml
name: Factory CI

on:
  pull_request:
    branches: [main]

jobs:
  technical-validation:
    name: Technical Validation
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Lint + Type check
        run: make lint
      - name: Unit + Integration tests
        run: pytest --cov=src --cov-fail-under=85
      - name: Coverage report
        uses: codecov/codecov-action@v3

  behavioral-validation:
    name: Behavioral Validation
    needs: technical-validation
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Gherkin scenarios
        run: pytest tests/behavioral/ -v
      - name: Scenario report
        uses: actions/upload-artifact@v4
        with:
          name: behavioral-report
          path: reports/behavioral/

  business-validation:
    name: Business Objective Validation
    needs: behavioral-validation
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: KPI tests
        run: pytest tests/business/ -v
      - name: Performance check
        run: pytest tests/performance/ -v

  ship-gate:
    name: Ship Gate
    needs: [technical-validation, behavioral-validation, business-validation]
    runs-on: ubuntu-latest
    steps:
      - name: All gates passed
        run: echo "✅ All verification layers passed — ready to ship"
```

---

## 7. The Human Role

At Level 5, the human is not inside the production loop. But this does not mean "humans are unnecessary." The human role has changed.

### 7.1 What Humans Do

**1. Define business objective**
This is the most critical task. The answer to "what should be built?" cannot be delegated away from humans. It requires human judgment, user understanding, and business reasoning.

**2. Design the verification framework**
What does "successful" mean? Which scenarios must pass? Which KPIs must be met? These are defined by humans.

**3. Judge outcomes**
Pipeline ran, all tests passed. But was the right thing built? Humans make this judgment.

**4. Make boundary decisions**
Architecture direction, new dependencies, security decisions, breaking changes—these require human decisions.

**5. Improve the system**
Improving the verification framework, optimizing the pipeline, defining new agent roles—these are ongoing human responsibilities.

### 7.2 What Humans Do Not Do

At Level 5, you do not:

- Write code
- Read diffs
- Write unit tests
- Write commit messages
- Open PRs

### 7.3 Intervention Protocol

When pipeline encounters a problem, human intervention is required. How intervention works should be explicit:

```markdown
# Intervention Protocol

## When Pipeline Stops

1. Read why it stopped (pipeline report)
2. Classify root cause:
   - Spec ambiguity → update spec, restart
   - Architecture decision needed → decide, write in docs/decisions
   - Technical blockage → consult architect agent
   - Security concern → review yourself, decide

3. Intervene, then: /factory [same task file]

## Where Do Repeated Interventions Go?

If you did the same intervention 3 times, it means this rule
should be added to CLAUDE.md or pipeline configuration.
Repeated human decisions must be taught to the system.
```

### 7.4 What "Judging Outcomes" Means

All tests may pass, yet the product may still do the wrong thing. This is the most subtle and most important human responsibility.

**Control questions:**

- Will users really use it this way?
- Is the scenario correct, or is the scenario itself written wrong?
- Does the success criterion reflect the real business goal?
- Is there a blind spot the pipeline cannot see?

For these questions, run the product, observe scenarios, and feel the outcome.

---

## 8. Quality and Trust System

### 8.1 Trust Pyramid

```
              ┌────────────────────┐
              │ Business Objective │  ← Human
              │      Judgment      │
              └────────────────────┘
           ┌──────────────────────────┐
           │  Behavioral Scenarios    │  ← Autonomous
           └──────────────────────────┘
        ┌──────────────────────────────────┐
        │   Integration + Unit Tests       │  ← Autonomous
        └──────────────────────────────────┘
     ┌──────────────────────────────────────────┐
     │    Lint + Type Check + Coverage          │  ← Autonomous
     └──────────────────────────────────────────┘
```

The wider the pyramid—that is, the more tests in each layer—the smaller and more reliable the area left for human judgment.

### 8.2 Closing Verification Gaps

When a production error occurs, ask: "Which verification layer should have caught this error?"

If the answer is "none," add that layer:

```
Production error → Root-cause analysis → Missing test/scenario found →
Add to verification framework → You won't see this error again
```

This loop is the continuous improvement mechanism at Level 5.

### 8.3 Quality Metrics

At Level 5, measure quality with these metrics:

| Metric                        | Level 5 Target       | How Measured           |
| ----------------------------- | -------------------- | ---------------------- |
| Test coverage                 | 85%+                 | CI report              |
| Behavioral scenario pass rate | 100%                 | Behavioral test report |
| KPI pass rate                 | 100%                 | Business test report   |
| Pipeline success rate         | 80%+ (first attempt) | Pipeline log           |
| Human intervention frequency  | Decreasing           | Weekly pipeline log    |
| Production error rate         | Decreasing           | Monitoring             |

**Most important trend:** Human intervention frequency should decrease over time. If it increases, there is a problem in the verification framework or spec quality.

---

## 9. Cost, Speed, and Scale Management

### 9.1 Model Selection — Level 5 Version

At Level 5, multiple agents run. Choosing the right model for each agent multiplies cost impact.

| Agent         | Model             | Rationale                                   |
| ------------- | ----------------- | ------------------------------------------- |
| Architect     | claude-opus-4-5   | Architecture decisions require high quality |
| Implementer   | claude-sonnet-4-6 | Quality-cost balance                        |
| Reviewer      | claude-haiku-4-5  | Fast, low cost                              |
| Validator     | claude-haiku-4-5  | Routine checks, speed matters               |
| Documentation | claude-haiku-4-5  | Low complexity                              |

### 9.2 Pipeline Cost Optimization

**Early exit:** If reviewer finds a BLOCKER, return to implementer; do not proceed to validator. Validator is expensive—avoid unnecessary runs.

```yaml
# pipeline configuration
reviewer_gate:
  on_blocker: "return_to_implementer" # skip validator
  on_warning: "continue_to_validator"
  on_clean: "continue_to_validator"
```

**Cache usage:** Do not re-read unchanged documents (CLAUDE.md, architecture decisions) for every agent run—serve from cache.

**Parallel validation:** If technical, behavioral, and business objective validation layers are independent, run them in parallel.

### 9.3 Scale: Big Output with a Small Team

The core economic thesis of Level 5: a few people can produce large output.

StrongDM example: 3 engineers manage the whole software factory.

What makes this scale possible:

- The stronger the verification framework, the less humans intervene
- As human intervention decreases, parallelism increases
- As parallelism increases, output grows

**Scale formula:**

```
Output = (Number of Agents × Parallel Tasks) / Human Intervention Time
```

Minimizing human intervention time = strengthening the verification framework.

---

## 10. Failure Modes and Recovery

### 10.1 Failure Mode: Hallucination Accumulation

**Symptom:** Each agent made individually reasonable decisions, but together produced an inconsistent system. Technical tests pass, behavior is wrong.

**Root cause:** Inter-agent context inconsistency. Architect decided one thing, implementer understood something else.

**Recovery:**

```
1. Identify which behavioral scenario is failing.
2. Compare architect decision vs implementation.
3. Where is context broken? Missing in ADR file?
4. Add missing context to CLAUDE.md or relevant ADR.
5. Re-run that feature from scratch with /factory.
```

**Prevention:** Architect agent should write every decision to ADR files. Implementer agent should read relevant ADRs at the start of each session.

---

### 10.2 Failure Mode: Verification Framework Blind Spots

**Symptom:** All tests pass, but real user complaints appear in production.

**Root cause:** Verification framework does not fully reflect real user behavior. Scenarios were written for ideal users; real users behave differently.

**Recovery:**

```
1. Write the exact complaint scenario (in Gherkin format).
2. Add to tests/behavioral/ — it should fail now.
3. Have AI system fix behavior so this scenario passes.
4. Update verification framework.
```

**Prevention:** Enrich scenarios with real user observation. Every user complaint is a source for a new scenario.

---

### 10.3 Failure Mode: Infinite Retry Loop

**Symptom:** Pipeline reviewer or validator fails, implementer fixes, fails again, fixes again. Loop never breaks.

**Root cause:** Business objective spec is insufficient. AI system cannot see the correct target.

**Recovery:**

```
1. Stop pipeline (stop before 3 attempts).
2. Open spec — which acceptance criterion keeps failing?
3. Check whether that criterion is ambiguous or contradictory.
4. Clarify the spec.
5. Run /factory from scratch.
```

**Prevention:** Fill the executive spec template completely. Especially do not skip "Constraints" and "Out of Scope" sections.

---

### 10.4 Failure Mode: Verification Collapse

**Symptom:** Tests pass but test nothing in reality. Coverage is high but behavior is wrong. (The false positive issue from Level 4, at larger scale in Level 5.)

**Recovery:**

```
1. Take the most critical behavioral scenario.
2. Intentionally break related implementation.
3. Scenario should fail — doesn't it? Scenario is written wrong.
4. Apply this test to all critical scenarios.
5. Remove non-failing scenarios from verification framework and rewrite them.
```

---

### 10.5 Failure Mode: Architectural Drift

**Symptom:** Contradictory patterns accumulate in the codebase over time. One part uses approach A, another part uses approach B.

**Root cause:** Architect agent decisions were not persistently recorded. Old decisions are unknown in new sessions.

**Recovery:**

```
1. Scan current patterns: "list all different patterns
   in the codebase, where are the contradictions?"
2. Decide which pattern is correct.
3. Write to ADR.
4. Add to CLAUDE.md.
5. Refactor task: fix inconsistent parts.
```

**Prevention:** Every architecture decision must be written under `docs/decisions/`. The "Architecture Decisions" section in CLAUDE.md should reference ADRs.

---

## 11. Level 5 Pitfalls

### 11.1 Pitfall: Verification Illusion

**Symptom:** You say "all tests pass, no problem" and never run the product.

**Reality:** Tests show correctness only within the boundaries of your verification framework. You do not know what happens outside those boundaries.

**Solution:** Periodically evaluate product from a real user perspective. At least once per sprint: "use the system like a real user."

---

### 11.2 Pitfall: Understanding Erosion

**Symptom:** You no longer understand critical parts of the system. When something goes wrong, you don't know what to do.

**Reality:** Level 5 removes writing code and routine review tasks—not understanding how the system works. Understanding remains mandatory.

**Solution:**

- In each sprint, read and understand one critical part of the system
- Do not just record architecture decisions; internalize why they were made
- Periodically ask: "How does this work?"

---

### 11.3 Pitfall: Spec Laziness

**Symptom:** As verification system gets stronger, you spend less time on specs. You think, "the system will handle it."

**Reality:** At Level 5, spec quality is even more critical. Bad spec → bad business objective definition → entire verification system validates the wrong thing.

**Solution:** Never skip executive spec quality checklist (5 questions). Good spec = good factory output.

---

### 11.4 Pitfall: Forgetting the Human Role

**Symptom:** When pipeline becomes fully automated, you cannot answer "what will you do now?"

**Reality:** At Level 5, the human role does not shrink—it changes. Less technical, more strategic.

**Core human work at Level 5:**

- Define the right business problems
- Enrich the verification framework with real user needs
- Decide what the system should produce
- See blind spots that pipeline cannot see

---

### 11.5 Pitfall: Security Blindness

**Symptom:** Pipeline passes all verifications but security vulnerabilities are found in production.

**Reality:** Automated security scans catch known vulnerabilities. Application-logic-specific vulnerabilities are often not detected in scenario-based tests.

**Solution:**

- Update security scenarios regularly
- Run periodic penetration testing (manual or tools)
- Maintain a list of security decisions (auth, payment, PII) that require human intervention

---

## 12. Level 5 Maturity Checklist

### Infrastructure

- [ ] Level 4 foundation is fully operational (test suite, reviewer agent, CI/CD)
- [ ] Architect, implementer, reviewer, validator agents are defined
- [ ] `/factory` pipeline command works
- [ ] Pipeline configuration (retry policy, intervention conditions) is defined
- [ ] Parallel agent execution is applied

### Verification Framework

- [ ] Behavioral scenario system is set up (Gherkin or equivalent)
- [ ] Business objective verification tests (KPI) exist
- [ ] Three-layer verification runs in CI
- [ ] Coverage is 85%+ and increasing
- [ ] No false-positive tests (verified)
- [ ] Every production error is added as a new scenario

### Spec System

- [ ] Executive spec template is used
- [ ] Spec has no technical detail — business objective language is used
- [ ] 5-question quality checklist is applied
- [ ] ADR system is active — all architecture decisions are recorded

### Pipeline Health

- [ ] Pipeline has 80%+ first-attempt success rate
- [ ] Human intervention frequency decreased over last 30 days
- [ ] If same intervention repeated 3 times, system was taught
- [ ] Recurring BLOCKER types were added to CLAUDE.md

### Human Role

- [ ] "Business objective definition" and "outcome judgment" roles are clear
- [ ] Intervention protocol is defined and applied
- [ ] Product is periodically evaluated from real user perspective
- [ ] Critical system parts are understood (no understanding erosion)

### Red Flags (You're Still at Level 4)

- Pipeline has less than 50% first-attempt success → improve spec quality
- Human intervention is increasing, not decreasing → verification framework is insufficient
- No behavioral scenarios → Level 5 is impossible without them
- Coverage below 85% → complete Level 4 foundation

### Red Flags (Problems at Level 5)

- Repeated production errors → add to verification framework
- You cannot answer "how does the system work?" → understanding erosion
- Spec writing keeps getting shorter → spec laziness pitfall
- Security incidents → update security scenarios

---

## Closing Note

Level 5 is not a destination; it is a maturity state. You do not simply "arrive" there—you **evolve** there over time, as your verification framework strengthens, pipeline reliability increases, and human intervention frequency decreases.

Shapiro's Dark Factory metaphor says: factory lights are off because robots do not need light. You are the person who builds the factory, designs it, and decides what gets produced. While the factory runs in the dark, you are drawing the blueprint of the next factory.

The core question is no longer "how is this implemented?" but: **"What should exist?"**

---

_Prepared based on Dan Shapiro's "5 Levels" framework._
_Forms a three-guide series together with Level 3 and Level 4 guides._
_Version 1.0_
