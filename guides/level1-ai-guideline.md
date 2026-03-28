# Level 1 AI-Assisted Development Guide

### Spicy Autocomplete: Using AI as a Powerful Search Engine

> **This guide is the entry book in Dan Shapiro’s 5 Levels series.**
> It is part of a larger guide sequence.
>
> **Core idea of Level 1:** You still write the code.
> AI is an assistant—a source of knowledge, a snippet provider,
> and an error explainer. Your role has not changed; your toolbox has expanded.

---

## About This Series

| Guide                                                | Level       | Role                      | Bottleneck                 |
| ---------------------------------------------------- | ----------- | ------------------------- | -------------------------- |
| **This guide**                                       | **Level 1** | **Developer, AI as tool** | **Knowledge access speed** |
| [Level 2 Guide](../guides/level2-ai-guideline.en.md) | Level 2     | Developer + AI            | Writing speed              |
| [Level 3 Guide](../guides/level3-ai-guideline.en.md) | Level 3     | Developer → Manager       | Review capacity            |
| [Level 4 Guide](../guides/level4-ai-guideline.en.md) | Level 4     | Manager → PM              | Spec clarity               |
| [Level 5 Guide](../guides/level5-ai-guideline.en.md) | Level 5     | PM → Executive            | Verification system        |

---

## Where Do You Stand?

**You are at Level 1 if:**

- You use AI occasionally, but not as a daily habit
- You ask ChatGPT or Claude questions and copy-paste the answer
- You sometimes accept autocomplete suggestions in your editor
- “How do I use AI well?” is somewhere in the back of your mind

**You are coming from Level 0 if:**

- You have never used AI coding tools so far
- You are unsure what to expect from AI
- You are still uncertain about “Can I trust it?” and “What is it useful for?”

**You are ready to move to Level 2 if:**

- You rely on AI every day, not just occasionally
- You apply answers with understanding instead of blind execution
- You can ask, “Why did it write this snippet this way?”
- You do things faster with AI that you could already do without it

---

## Table of Contents

1. [Mindset: How Level 1 Thinks](#1-mindset)
2. [Tool Selection and First Setup](#2-tool-selection-and-first-setup)
3. [Core Usage Scenarios](#3-core-usage-scenarios)
4. [The Art of Asking Questions](#4-the-art-of-asking-questions)
5. [Using Code Snippets](#5-using-code-snippets)
6. [Debugging Error Messages](#6-debugging-error-messages)
7. [AI as a Learning Tool](#7-ai-as-a-learning-tool)
8. [Writing Documentation and Comments](#8-writing-documentation-and-comments)
9. [Knowing the Boundaries](#9-knowing-the-boundaries)
10. [Level 1 Pitfalls](#10-level-1-pitfalls)
11. [Failure Modes and Recovery](#11-failure-modes-and-recovery)
12. [Preparing for the Move to Level 2](#12-preparing-for-the-move-to-level-2)
13. [Level 1 Maturity Checklist](#13-level-1-maturity-checklist)

---

## 1. Mindset

### What Level 1 Is—and Is Not

In Shapiro’s framework, Level 1 sounds simple: “Use AI like a search engine.” But that definition is deceptively small. Applying Level 1 correctly is the foundation for moving into Level 2.

|                              | Level 0              | Level 1                          |
| ---------------------------- | -------------------- | -------------------------------- |
| **Using AI**                 | Never or rarely      | Regularly, for specific tasks    |
| **How you use it**           | Random questions     | Purposeful, contextual questions |
| **What you do with answers** | Copy-paste           | Understand, adapt, apply         |
| **Ownership of outcome**     | Feels like AI’s      | Yours—AI only accelerated it     |
| **Confidence level**         | “Hope this is right” | “I verified it; it’s correct”    |

### The Core Equation of Level 1

```
┌──────────────────────────────────────────────┐
│             LEVEL 1 EQUATION                 │
│                                              │
│   Right Question + Critical Reading = Gain   │
│                                              │
│   If the question is weak, the answer fails. │
│   Applying without reading is dangerous.     │
└──────────────────────────────────────────────┘
```

### What Changes and What Does Not at Level 1

**What does not change:**

- You write the code
- Architectural decisions are still yours
- You judge what is correct
- Responsibility for the code is yours

**What changes:**

- Instead of spending time searching docs, you ask AI first
- For simple errors, you go to AI before Stack Overflow
- You generate boilerplate and repetitive structures with AI
- You ask AI to explain concepts you do not fully know

### Expectation Management at Level 1

AI is not perfect. Internalizing that at Level 1 creates healthy ground for every higher level.

**What AI is good at:**

- Common patterns and known solutions
- Syntax help and boilerplate
- Explaining error messages
- Concept explanations and teaching
- Documentation and comment drafting

**What AI is weak at:**

- Up-to-date library versions
- Decisions that require project-specific context
- Real-time information (latest news, fresh releases)
- Runtime behavior and performance prediction
- Security guarantees

---

## 2. Tool Selection and First Setup

### 2.1 Tool Map for Level 1

At Level 1, there are two main use cases: question-answering and line completion. You can use separate tools for each, or a single tool that combines both.

**Q&A (Chat) Tools:**

| Tool                  | Where      | Best At                                    |
| --------------------- | ---------- | ------------------------------------------ |
| Claude (claude.ai)    | Browser    | Long explanations, code analysis, learning |
| ChatGPT (chatgpt.com) | Browser    | General questions, fast responses          |
| GitHub Copilot Chat   | In VS Code | Asking without leaving the editor          |
| Cursor Chat           | In Cursor  | Code-aware integrated querying             |

**Line Completion Tools:**

| Tool           | Editor             | Notes                      |
| -------------- | ------------------ | -------------------------- |
| GitHub Copilot | VS Code, JetBrains | Most common and stable     |
| Cursor         | Its own editor     | Chat + completion together |
| Codeium        | VS Code, JetBrains | Free option                |

**Level 1 recommendation:** Open Claude or ChatGPT in your browser, and install GitHub Copilot or Codeium in your editor. Two tools, two scenarios—enough to start well.

### 2.2 GitHub Copilot Setup

```bash
# VS Code extension
code --install-extension GitHub.copilot

# For JetBrains:
# Settings → Plugins → Search "GitHub Copilot" → Install
```

**Initial settings:**

```json
// VS Code settings.json
{
  "github.copilot.enable": {
    "*": true,
    "yaml": false, // Disable in YAML (sensitive config files)
    "markdown": false // Disable in Markdown (can be distracting while writing)
  },
  "editor.inlineSuggest.enabled": true
}
```

**Core shortcuts:**

| Shortcut             | Action               |
| -------------------- | -------------------- |
| `Tab`                | Accept suggestion    |
| `Esc`                | Reject suggestion    |
| `Alt+]` / `Option+]` | Next suggestion      |
| `Alt+[` / `Option+[` | Previous suggestion  |
| `Ctrl+Enter`         | Show all suggestions |

### 2.3 Using Claude or ChatGPT Efficiently

Build these habits when using browser chat tools:

**Keep a dedicated tab/window:** Switching between editor and chat should be quick.

**Save important exchanges:** Put key answers in a notes file. AI chat history may not always remember context reliably.

**New topic = new chat:** Start a new chat when the topic changes. Old context can pollute the new one.

### 2.4 Know How to Turn Completion On/Off

Inline completion is not always helpful. Disable it in these situations:

```json
// VS Code settings.json — temporary disable
{
  "github.copilot.enable": {
    "plaintext": false, // While writing plain text
    "markdown": false // While writing documentation
  }
}
```

Or toggle temporarily via command palette:
`Ctrl+Shift+P` → "Copilot: Toggle Completions"

---

## 3. Core Usage Scenarios

At Level 1, knowing when to use AI is as important as knowing when not to.

### 3.1 Scenario: Syntax Help

Use AI when you need to recall language/framework syntax:

```
"What are multiple ways to sort a list in ascending order
in Python? What are the differences?"

"What is the difference between async/await and promise.then()
in JavaScript? When should I use each?"

"Show the difference between LEFT JOIN and INNER JOIN in SQL
with an example"
```

**Why this works well:** These are well-defined questions with lower risk of wrong answers.

### 3.2 Scenario: Asking for Boilerplate

For repetitive structures you do not want to write from scratch:

```
"Write a simple CRUD endpoint template in FastAPI.
Model: Product (id, name, price, stock)"

"Write a controlled form component template in React.
Fields: email and password"

"Write a pytest test file template"
```

**What you do:** Take the template, adapt it to your project, and understand every line.

### 3.3 Scenario: Small Tasks

Specific, scoped, well-defined tasks:

```
"Write a docstring for this function: [function code]"

"Explain what this regex does: /^\d{3}-\d{4}$/"

"Sort this list alphabetically: [list]"

"Make this SQL query more readable: [query]"
```

**Rule:** The narrower and clearer the task, the more reliable the AI output.

### 3.4 Scenario: Error Explanation

Understand an error message first—before solving it:

```
"What does this Python error mean:
TypeError: 'NoneType' object is not subscriptable"

"In which situations does this happen?
KeyError: 'user_id'"
```

After understanding it, solve it yourself or ask for a solution.

### 3.5 Scenario: Concept Explanation

Learn technical concepts you do not know (or do not fully grasp):

```
"What is a database index, and when is it used?
Explain with a simple example."

"What is dependency injection? Show with a Python example."

"What is the core difference between REST API and GraphQL?"
```

---

## 4. The Art of Asking Questions

The most critical Level 1 skill is asking the right question. Bad question, bad answer—this is a question-quality problem, not an AI problem.

### 4.1 The Three Elements of a Good Question

```
1. CONTEXT  → What are you working on?
2. GOAL     → What are you trying to achieve?
3. CONSTRAINT → What should not be used/what must be avoided?
```

**Example:**

```
❌ "How do I hash a password?"

✅ "In my Python 3.12 project, how should I hash user
   passwords before storing them in the database?
   I want a secure method like Bcrypt or Argon2.
   Show both hashing and verification code."
```

### 4.2 Question Patterns

**“How to do X?” question:**

```
"In [Language/Framework], what is the best approach for
[what I want to do]? [add constraints if any]"
```

**“Why?” question:**

```
"Why does [code block or concept] produce
[the behavior you observed]? [context]"
```

**“Which is better?” question:**

```
"Between [A] and [B], which is better for [specific case]?
Explain the trade-offs."
```

**“Explain this” question:**

```
"What does this [code/concept/error] do?
My level: [beginner/intermediate/advanced]
Explain with an example."
```

### 4.3 Including Context

AI does not know you. In each conversation, you supply context:

**Project context:**

```
"I’m working on a Python FastAPI project.
I use PostgreSQL.
I am currently building the authentication module.
My question: [question]"
```

**Skill-level context:**

```
"I just started Python. I know basic OOP.
Can you explain [concept] at beginner level?"
```

**Code context:**

```
"I currently have this function: [code]
I want to add [feature] to it."
```

### 4.4 Follow-up Questions

The first answer may not be enough. Ask follow-ups freely:

```
"What are the downsides of this approach?"
"Is there a simpler way to write this?"
"How is this used in real projects? Can you show an example?"
"Why does this work this way? Explain the underlying reason."
```

---

## 5. Using Code Snippets

Pasting AI-generated snippets directly into your project is the most common—and most dangerous—Level 1 habit.

### 5.1 Snippet Intake and Application Protocol

Apply these steps for every snippet:

```
1. READ       → Understand what the snippet does
2. VERIFY     → Is this really what you need?
3. ADAPT      → Adjust names/variables to your project
4. TEST       → Does it work? Does it match expected behavior?
5. OWN IT     → It is now your code
```

### 5.2 Questions to Understand a Snippet

Before applying code you do not fully understand, ask AI—or yourself:

```
"What does each line of this snippet do?
[snippet]
Explain line by line."
```

Pay special attention to:

```
□ Which libraries are imported? Are they in my project?
□ Any hardcoded values? Do I need to change them?
□ Are error cases handled?
□ Any security-sensitive part? (SQL, user input)
□ Which Python/JS/etc. version does this assume?
```

### 5.3 Library Version Check

AI uses patterns from its training data—library versions may be outdated:

```bash
# Which version do you have in your project?
pip show requests
npm list react

# Which version is the AI snippet based on?
# If unclear, ask:
```

```
"Which [library] version is this snippet for?
I use [X.Y.Z] — is it compatible?"
```

### 5.4 Adapting a Snippet to Your Project

AI produces generic code. Adapting it to your project is your job:

```python
# Generic code from AI:
def get_user(user_id):
    conn = sqlite3.connect('database.db')
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
    return cursor.fetchone()

# Adapted code for the project:
async def get_user(db: AsyncSession, user_id: int) -> User | None:
    result = await db.execute(
        select(User).where(User.id == user_id)
    )
    return result.scalar_one_or_none()
```

While adapting:

- Align with the project’s DB/ORM structure
- Match the typing system (type hints, TypeScript, etc.)
- Follow the project’s error-handling patterns
- Follow naming conventions

---

## 6. Debugging Error Messages

### 6.1 How to Provide an Error to AI

**Wrong way:**

```
"There is an error, fix it"
```

**Right way:**

```
Error message:
[full error text — including stack trace]

Context:
- What I was doing: [short explanation]
- Which file/line: [if available]
- Last change I made: [if available]

What I want:
Explain what this error means.
List possible causes.
```

### 6.2 Learn to Read Stack Traces

A stack trace is the full story of the error. Learn to read it before asking AI—this is a core developer skill.

```python
# Example stack trace:
Traceback (most recent call last):
  File "main.py", line 15, in <module>    # ← Where it was triggered
    result = process_user(None)
  File "utils.py", line 8, in process_user  # ← Call chain
    return user['name'].upper()
KeyError: 'name'                            # ← Root error
```

**Reading order:** Bottom to top. The last line is the root error; higher lines show where it happened.

When sending errors to AI, include the full stack trace—not only the final line.

### 6.3 Error Categories and AI Reliability

| Error Type      | AI Reliability | Why                      |
| --------------- | -------------- | ------------------------ |
| Syntax error    | Very high      | Clear and well-defined   |
| Import error    | High           | Library knowledge        |
| Type error      | High           | Language rules are clear |
| Logic bug       | Medium         | Context-dependent        |
| Race condition  | Low            | Runtime-dependent        |
| Environment bug | Low            | System-specific          |

### 6.4 Do Not Apply AI Fixes Blindly

```
❌ Don’t:
AI gives answer → copy-paste → "works, done"

✅ Do:
AI gives answer → understand what it does → explain in your own words → apply
```

A fix you apply without understanding will not prevent the same issue elsewhere.

---

## 7. AI as a Learning Tool

This is one of the most valuable—and underused—parts of Level 1. AI can function as a truly personalized teacher.

### 7.1 Learning Concepts

```
"What is recursion? Explain with Fibonacci.
Walk through Python code step by step."

"Why is Big O notation important?
Give a real-life analogy, then explain with code."

"How do clients communicate with a REST API?
Explain HTTP methods (GET, POST, PUT, DELETE) with examples."
```

### 7.2 Improving Code Reading Skills

Use AI to understand unfamiliar code:

```
"What does this Python code do? Explain each line:
[code block]"

"Which design pattern is used in this function?
Why was that pattern chosen here?"

"Translate this SQL query into plain English"
```

### 7.3 Learning Alternative Approaches

If you only know one way, ask for more:

```
"I wrote this function like this: [code]
Are there other ways to do the same thing?
Explain pros and cons of each approach."
```

### 7.4 The Power of “Why?”

Asking “why” instead of only “how” leads to deeper learning:

```
"Why is using mutable default arguments in Python problematic?"
"Why does the N+1 query problem happen in SQL?"
"Why do we use async/await? Is it only for speed?"
```

### 7.5 Creating a Learning Plan

```
"I just started Python and want to do web development.
What should I learn first? Suggest a 3-month roadmap.
How much time should I spend each week?"
```

AI suggestions are a starting point—not your only source.

---

## 8. Writing Documentation and Comments

At Level 1, one of AI’s cleanest wins is documentation and comment writing. These tasks are time-consuming, predictable, and AI handles them well.

### 8.1 Function Docstrings

```python
# Write the function, ask AI for a docstring:

def calculate_compound_interest(principal, rate, time, n=12):
    return principal * (1 + rate/n) ** (n*time)
```

```
"Write a Google-style docstring for this Python function:
[function code]

It should include:
- What it does (1-line summary)
- Parameters and their types
- Return value and type
- Example usage"
```

### 8.2 Class Documentation

```
"Write a comprehensive docstring for this Python class:
[class code]

Include:
- Purpose of the class
- Attributes
- Usage example"
```

### 8.3 Inline Comments

To add comments for complex logic:

```
"Add comments to the hard-to-understand parts of this code.
Skip obvious lines:
[code block]"
```

**Note:** AI may add too many comments. Remove unnecessary ones:

```python
# ❌ Unnecessary comment (AI may generate these):
x = x + 1  # add 1 to x

# ✅ Useful comment:
retry_count += 1  # Max 3 retries when rate limit is hit
```

### 8.4 Writing README Files

```
"Write a README.md for this project.
Project: [short description]
Stack: [technologies]
Features: [main features]

It should include:
- Project description
- Setup steps
- Usage example
- Contribution guide (optional)"
```

---

## 9. Knowing the Boundaries

At Level 1, knowing what AI cannot do is as important as knowing what it can do.

### 9.1 Cases Where You Should Not Trust AI

**Current information:**

```
# Do not rely on AI for questions like:
"What changed in the latest React version?"
"Which APIs are deprecated in [Library] X.Y.Z?"
"Is a patch available for [security issue]?"

# Use instead: Official docs, GitHub releases, changelogs
```

**Specific security guarantees:**

```
# Don’t ask AI for final guarantees:
"Is this authentication code secure?"
→ AI may say "yes" but cannot guarantee it.

# Use instead: OWASP guides, security audits, expert review
```

**Complex architecture decisions:**

```
# At Level 1, AI should not be your sole source:
"Should I use microservices or a monolith?"
"Which database is best?"

# Use instead: Senior developer input, requirement-driven research
```

### 9.2 Build a Verification Habit

Verify every critical piece of information from AI:

| Information Type   | Verification Source              |
| ------------------ | -------------------------------- |
| Library usage      | Official documentation           |
| Security approach  | OWASP, security standards        |
| Performance claims | Your own measurements/benchmarks |
| Framework behavior | Official docs, tests             |
| “Best practice”    | Multiple independent sources     |

```bash
# Build quick access habits for docs:
# Python → docs.python.org
# JavaScript → developer.mozilla.org
# Libraries → official library website
```

### 9.3 Understand the “Knowledge Date” Problem

AI knowledge is current up to a certain date. This has practical consequences:

```
# Risky situations:
- Asking for the “newest” or “latest” Python syntax
- Asking about newly released framework versions
- Using APIs that were deprecated last year

# Practical fix:
For every important snippet ask:
"Which version of [library name] is this valid for?"
```

---

## 10. Level 1 Pitfalls

### 10.1 Pitfall: Copy-Paste Development

**Symptom:** AI answers, you paste, “it works, done.” You do not know what it does.

**Why it is dangerous:** When something breaks, you are stuck. You do not understand your own codebase. Learning drops to zero.

**Fix:**

```
Ask yourself for every snippet:
"What exactly is this code doing?"
"Why is this line here?"
"Why do we need this library?"

If you cannot answer, ask AI to explain, then apply.
```

---

### 10.2 Pitfall: Asking AI About Everything

**Symptom:** You ask AI even for things you could solve in 2 minutes. You stop thinking.

**Why it is dangerous:** Your problem-solving muscle gets weaker. Instead of thinking “How can I solve this?”, you default to “I’ll just ask AI.”

**Fix:** Use the 5-minute solo rule. Try to solve it yourself for 5 minutes first. If still blocked, ask AI. At Level 1, the duration can be short—the key is building the habit.

---

### 10.3 Pitfall: Distrusting AI Completely (Reverse Pitfall)

**Symptom:** You treat every AI output as suspicious and apply nothing. “It’s unreliable.”

**Reality:** AI is neither fully reliable nor fully unreliable. It is highly reliable for some tasks and weak for others. You need to learn the difference.

**Fix:** Apply the table in Section 9. Categorize what to trust and what to verify. Both extremes are wrong: trust everything or trust nothing.

---

### 10.4 Pitfall: Asking Without Context

**Symptom:** You ask “How do I do this?”, AI gives generic answers, they do not fit your project, and you get frustrated.

**Example:**

```
❌ "How do I connect to a database?"
→ AI returns answers for 5 different DBs and 3 libraries

✅ "In my Python 3.12 + FastAPI project, how do I connect to PostgreSQL
   using asyncpg?
   How should I configure a connection pool?"
→ AI gives exactly what you need
```

---

### 10.5 Pitfall: Version Blindness

**Symptom:** AI gives a snippet, you apply it, it fails. You conclude “AI is wrong,” but your library version differs.

**Common example:**

```python
# AI may return this for Python 3.9:
from typing import List, Dict, Optional

# In Python 3.10+ this is now common:
list[dict[str, int]] | None
```

**Fix:** Ask version questions for every important snippet:

```
"Which version of [library] is this for?
I’m using [X.Y.Z]."
```

---

### 10.6 Pitfall: Security Blindness

**Symptom:** AI generates working code, but you miss security issues.

**Most common AI-generated security issues:**

```python
# ❌ SQL Injection risk — AI can produce this:
query = f"SELECT * FROM users WHERE name = '{user_input}'"

# ✅ Parameterized query:
query = "SELECT * FROM users WHERE name = %s"
cursor.execute(query, (user_input,))
```

```python
# ❌ Hardcoded secret:
API_KEY = "sk-abc123xyz"  # AI may place placeholder text; you may replace with real key

# ✅ Read from environment:
API_KEY = os.getenv("API_KEY")
```

**Check every snippet:**

```
□ Is user input passed directly into SQL?
□ Are secrets/keys/passwords in source code?
□ Is user input used without validation?
```

---

## 11. Failure Modes and Recovery

### 11.1 Failure Mode: Hallucination

**Symptom:** AI suggests a function/method/library that does not exist. You apply it and get “module not found” or “attribute error.”

**Common examples:**

```python
# AI suggested:
import pandas as pd
df.smart_merge(other_df, on='id')  # This method does not exist!

# Or:
from fastapi import AutoRouter  # This import does not exist!
```

**Recovery:**

```
1. Open official documentation
2. Tell AI: "This method/import does not exist.
   Find the correct alternative for [library X]."
3. Verify AI’s new suggestion against docs
```

---

### 11.2 Failure Mode: Wrong Solution Applied

**Symptom:** AI suggests something, you apply it, and something else breaks. Or it appears to work but produces wrong results.

**Recovery:**

```bash
# Roll back with Git
git diff                     # See what changed
git checkout -- file.py      # Restore a single file
git stash                    # Temporarily store all changes
```

**Prevention:**

```bash
# Before any major AI application, create a checkpoint commit:
git add -A
git commit -m "chore: checkpoint before AI application"

# If needed:
git revert HEAD
```

---

### 11.3 Failure Mode: Accumulating Code You Do Not Understand

**Symptom:** Weeks pass, and parts of the codebase written by AI pile up without your understanding. When something breaks, you do not know what to do.

**Recovery:**

```
1. Identify parts you do not understand
2. Ask AI to explain each one:
   "Explain this code block line by line: [code]"
3. Keep asking until you understand
4. Add what you learned as comments where needed
```

**Prevention:** Apply the snippet protocol in Section 5.1. No snippet should be merged without understanding.

---

### 11.4 Failure Mode: Constantly Changing Code

**Symptom:** AI suggests one fix, it fails. AI suggests another, still fails. After 5 versions, you are far from the original working code.

**Recovery:**

```bash
# 1. Stop. Return to Git history.
git log --oneline -10
git checkout [last working commit hash]

# 2. Reframe the problem:
"This is exactly what I’m trying to do now: [clear description]
What we tried so far: [list]
What is the real blocker?"

# 3. Restart clean
```

---

## 12. Preparing for the Move to Level 2

### 12.1 What Level 2 Is and Why It Is Different

At Level 1, AI is a tool in your toolbox—you pull it out when needed.
At Level 2, AI is a constant partner—always open in your editor, writing with you continuously.

This looks like a small difference, but in practice:

|                       | Level 1             | Level 2                   |
| --------------------- | ------------------- | ------------------------- |
| **When AI is active** | When needed         | Always on                 |
| **Task size**         | Line/snippet        | Function/module           |
| **Instruction style** | Q&A                 | Task delegation           |
| **Output control**    | You read everything | Fast scanning             |
| **Primary tool**      | Browser chat        | Chat + editor integration |

### 12.2 Preparation Steps for Level 2

**Step 1 — Set up editor integration:**

```bash
# Install GitHub Copilot or Cursor
# Not browser-only chat — AI inside the editor
code --install-extension GitHub.copilot
```

**Step 2 — Practice asking for larger snippets:**
Until now, you asked for single lines or short blocks. Now ask for full functions:

```
"Write a complete Python function for user registration.
Parameters: email, password.
Hash password with bcrypt and save to database."
```

Read, understand, and adapt what AI generates.

**Step 3 — Actually use line completion:**
With Cursor or Copilot enabled, start coding and build the habit of accepting suggestions with Tab. It may feel slower at first—this is temporary.

**Step 4 — Create `.cursorrules` or an equivalent project directive:**
At Level 2, AI needs project awareness:

```markdown
# .cursorrules

This project uses Python 3.12 + FastAPI.
Database: PostgreSQL, ORM: SQLAlchemy async.
Code style: snake_case, type hints are mandatory.
```

### 12.3 Move to the Level 2 Guide

The Level 2 guide covers:

- Using chat and line completion together efficiently
- Context management and `@file` references
- Boilerplate generation, pattern tracking, transformation patterns
- Inline editing (Cmd+K)
- Level 2 pitfalls and failure modes
- Criteria for moving to Level 3

**[→ Go to Level 2 Guide](../guides/level2-ai-guideline.en.md)**

---

## 13. Level 1 Maturity Checklist

### Tools and Setup

- [ ] At least one chat tool is actively used (Claude, ChatGPT, Copilot Chat)
- [ ] Basic line completion is enabled in the editor (Copilot, Codeium, or equivalent)
- [ ] Sensitive files are excluded—`.env` and secrets are not exposed to AI
- [ ] Core shortcuts are learned (accept, reject, open chat)

### Core Usage

- [ ] The 5 core scenarios are practiced: syntax, boilerplate, small tasks, error explanation, concept learning
- [ ] Every question includes context (project, language, intended goal)
- [ ] Constraints are included in prompts
- [ ] Follow-up questioning is used when needed

### Quality and Trust

- [ ] No snippet is applied without understanding
- [ ] Library version is checked for critical snippets
- [ ] Security checks are done for each snippet (SQL, secrets, validation)
- [ ] Git checkpoint habit exists before major AI applications

### Knowing Boundaries

- [ ] AI’s strengths and weaknesses are understood
- [ ] Official documentation is used for up-to-date information
- [ ] “Verify first, then trust” reflex is established
- [ ] You know how to recover when hallucinations occur

### Level 2 Readiness

- [ ] You can request and apply full function-sized snippets
- [ ] Editor integration has been tested (Copilot or Cursor)
- [ ] You started regularly accepting line completions
- [ ] A project directive has been created (`.cursorrules` or equivalent)

### Red Flags (You Are Still at Level 0)

- You never use AI → Ask AI one question today
- You only use Stack Overflow/Google → Ask AI the same question and compare
- You say “AI is unreliable” and avoid trying → Read the Section 9 table

### Red Flags (Problems Within Level 1)

- You apply every snippet without understanding and keep hitting issues → Use the snippet protocol
- You constantly hit hallucinations → Make official docs your primary source
- AI responses do not fit your case → Improve context quality (Section 4)

### Red Flags (You Can Move to Level 2)

- You use AI daily and it is now a habit → Time for Level 2
- You can request and understand function-sized snippets → Time for Level 2
- You tested editor integration and feel comfortable → Time for Level 2

---

## Closing Note

Level 1 looks small. But without a solid Level 1, higher levels stand on weak ground.

If the “apply without understanding” reflex starts at Level 1, it will follow you to Level 5. If the “verification” habit does not form at Level 1, it usually never forms.

When you complete this guide, what you truly gain is not a tool—it is a set of habits:

- Ask better questions
- Apply with understanding
- Trust through verification

These three habits are the foundation for the rest of the series.

---

_Prepared based on Dan Shapiro’s “5 Levels” framework._
_Together with Levels 2, 3, 4, and 5, this forms a five-part series._
_Version 1.0_
