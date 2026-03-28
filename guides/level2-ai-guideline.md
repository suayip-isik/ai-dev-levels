# Level 2 AI-Assisted Development Guide

### From Spicy Autocomplete to Junior Developer Partnership

> **This guide is part of Dan Shapiro’s 5 Level series.**
> It is designed to be read together with the other guides.
>
> **The essence of Level 2:** AI no longer just completes lines —
> it thinks on your behalf. You still feel like
> you’re writing every line, but in reality you are writing with AI.
> The role didn’t change, the speed did.

---

## About This Series

| Guide                                             | Level       | Role                | Bottleneck          |
| ------------------------------------------------- | ----------- | ------------------- | ------------------- |
| **This guide**                                    | **Level 2** | **Developer + AI**  | **Writing speed**   |
| [Level 3 Guide](../guides/level3-ai-guideline.md) | Level 3     | Developer → Manager | Review capacity     |
| [Level 4 Guide](../guides/level4-ai-guideline.md) | Level 4     | Manager → PM        | Spec clarity        |
| [Level 5 Guide](../guides/level5-ai-guideline.md) | Level 5     | PM → Executive      | Verification system |

---

## Where Do You Stand?

**You are at Level 2 if:**

- You actively use Cursor, Claude, or GitHub Copilot
- You often accept AI suggestions, but you still guide every line
- You could do the same work without AI — just more slowly
- You say “AI is helping me,” not “AI is writing”

**You’re coming from Level 1 if:**

- Until now, you used AI like a search engine
- Sometimes you copied and pasted code snippets from AI
- You mostly rejected AI suggestions, or accepted them with minor edits

**You’re ready to move to Level 3 if:**

- You can have AI write whole functions, not just single lines
- You can read and understand AI-generated code without tracing line by line
- You have started saying “I explained it wrong to AI” instead of “AI wrote it wrong”
- You can break a large feature into parts

---

## Table of Contents

1. [Mindset: How Level 2 Thinks](#1-mindset)
2. [Tool Selection and Setup](#2-tool-selection-and-setup)
3. [Core Usage Patterns](#3-core-usage-patterns)
4. [Context Management](#4-context-management)
5. [Code Completion and Inline Generation](#5-code-completion-and-inline-generation)
6. [Chat-Based Development](#6-chat-based-development)
7. [Troubleshooting and Debugging](#7-troubleshooting-and-debugging)
8. [Refactoring and Improvement](#8-refactoring-and-improvement)
9. [Effective Communication with AI](#9-effective-communication-with-ai)
10. [Level 2 Pitfalls](#10-level-2-pitfalls)
11. [Failure Modes and Recovery](#11-failure-modes-and-recovery)
12. [Preparing for Transition to Level 3](#12-preparing-for-transition-to-level-3)
13. [Level 2 Maturity Checklist](#13-level-2-maturity-checklist)

---

## 1. Mindset

### The Core of Moving from Level 1 to Level 2

At Level 1, AI was a tool — you used it when needed, then closed it.
At Level 2, AI is a partner — always on, always thinking.

|                                   | Level 1                      | Level 2                              |
| --------------------------------- | ---------------------------- | ------------------------------------ |
| **When AI is active**             | When needed                  | Always                               |
| **What it’s used for**            | Search, snippets             | Writing together                     |
| **Directive style**               | “What does this regex mean?” | “Let’s write this function together” |
| **Who writes the code**           | You                          | You + AI, together                   |
| **AI suggestion acceptance rate** | Low                          | High                                 |
| **Code ownership**                | Fully yours                  | Shared production                    |

### The Fundamental Truth of Level 2

The speed gain at Level 2 is real — but understanding why you gain it is important.

```
┌──────────────────────────────────────────────────┐
│               LEVEL 2 EQUATION                  │
│                                                  │
│   You Direct  +  AI Completes  =  Speed          │
│                                                  │
│   Without direction, AI generates randomly.      │
│   You gain speed without losing control.         │
└──────────────────────────────────────────────────┘
```

**Where the speed comes from:**

- You no longer write boilerplate code
- You no longer stop to remember syntax
- You show repetitive patterns once, then let AI continue
- You spend less time on tests and documentation

**Where the speed does not come from:**

- Your thinking process did not speed up — this does not change at Level 2
- Architectural decisions are still yours
- Verifying code correctness is still yours

### Shapiro’s Warning

One of the most critical points in Shapiro’s framework for Level 2 is this:

> _“Most ‘AI-native’ developers are here. And they think they’re done here. They are not.”_

Level 2 feels good. You’re faster, efficient, and can say “I use AI.” That feeling is misleading — because the real gain is in Level 3 and beyond. Level 2 is a transition point, not the final stop.

---

## 2. Tool Selection and Setup

### 2.1 The Right Tool for Level 2

Not all AI coding tools are the same for Level 2. There are two basic categories:

**Line completion tools (between Level 1 and 2):**

- GitHub Copilot (basic mode)
- Tabnine
- Codeium

These tools complete as you type. They are usable for Level 2 but limited.

**Chat + completion tools (ideal for Level 2):**

- Cursor
- Windsurf
- Claude (web/API) + any editor
- GitHub Copilot Chat

These tools both complete lines and generate large blocks through chat. You get the full potential of Level 2 with them.

**Recommendation:** Start with Cursor or Windsurf. Both offer chat + completion + file-level understanding in one interface.

### 2.2 Cursor Setup

```bash
# Download and install from cursor.com

# At first launch:
# 1. Enter your OpenAI or Anthropic API key (or subscribe to Cursor Pro)
# 2. Import VS Code settings (if any)
# 3. Choose your preferred model: claude-sonnet-4-6 is recommended
```

**Core shortcuts in Cursor:**

| Shortcut                       | Function                                      |
| ------------------------------ | --------------------------------------------- |
| `Tab`                          | Accept line completion                        |
| `Esc`                          | Reject completion                             |
| `Ctrl+K` (Win) / `Cmd+K` (Mac) | Inline editing — change selected code with AI |
| `Ctrl+L` / `Cmd+L`             | Open chat panel                               |
| `Ctrl+I` / `Cmd+I`             | Composer — multi-file change                  |
| `@` (inside chat)              | Reference file, folder, or document           |

### 2.3 GitHub Copilot Setup

```bash
# Install the VS Code extension
code --install-extension GitHub.copilot
code --install-extension GitHub.copilot-chat

# Sign in
# VS Code command palette → "GitHub Copilot: Sign In"
```

**Copilot Chat shortcuts:**

| Shortcut           | Function                       |
| ------------------ | ------------------------------ |
| `Ctrl+I` / `Cmd+I` | Inline chat — on selected code |
| `Ctrl+Shift+I`     | Chat panel                     |
| `/explain`         | Explain selected code          |
| `/fix`             | Fix the error                  |
| `/tests`           | Write tests                    |
| `/doc`             | Write documentation            |

### 2.4 Core Configuration

Before using your AI tool, apply these configurations. These steps directly affect quality at Level 2:

**Exclude files in editor:**

```
# .gitignore and .cursorignore / .copilotignore
.env
.env.local
*.secret
credentials/
```

Prevent AI from accessing sensitive files.

**Project-level AI directive:**
At Level 2, you don’t need a formal file like CLAUDE.md yet, but even creating a `.cursorrules` or `copilot-instructions.md` file improves output quality:

```markdown
# .cursorrules (for Cursor) or

# .github/copilot-instructions.md (for Copilot)

This project uses [Python/TypeScript/etc.].
Code style: [snake_case/camelCase]
Test framework: [pytest/Jest/etc.]
Write a short comment line for every function.
Do not silently swallow error cases.
```

**The path from `.cursorrules` to CLAUDE.md:**
This file is the seed of a practice that grows with every level. At Level 3, it becomes `CLAUDE.md` — the same idea, but placed at the project root and expanded to cover architecture decisions, file conventions, and review rules. You do not need to wait until Level 3 to start. Add a rule every time AI produces output that doesn’t match your expectations; your directive file is the memory of what you have already corrected.

---

## 3. Core Usage Patterns

At Level 2, what you use AI for and how you use it determines your productivity. These five core patterns form the backbone of Level 2.

### 3.1 Pattern 1: Boilerplate Generation

The simplest and fastest gain. Have AI write repetitive structures:

```python
# You write:
# FastAPI endpoint for creating a user

# AI completes:
@router.post("/users", response_model=UserResponse, status_code=201)
async def create_user(
    user_data: UserCreate,
    db: AsyncSession = Depends(get_db)
) -> UserResponse:
    """Create a new user."""
    existing = await user_repo.get_by_email(db, user_data.email)
    if existing:
        raise HTTPException(status_code=409, detail="Email already exists")
    user = await user_repo.create(db, user_data)
    return UserResponse.from_orm(user)
```

**When to use:** Whenever opening each new endpoint, model, component, or service file.

### 3.2 Pattern 2: Pattern Continuation

Write something once, AI continues the rest:

```python
# You wrote:
def validate_email(email: str) -> bool:
    """Validate email format."""
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return bool(re.match(pattern, email))

def validate_phone(phone: str) -> bool:
    # AI continues from here — following the same pattern
```

**When to use:** While writing similar functions in series, or adding multiple items of the same kind into one file.

### 3.3 Pattern 3: Transformation

Convert an existing thing into another form:

```
# In chat:
"Make this Python function async:
[function code]"

"Convert this REST endpoint into a GraphQL resolver"

"Convert this class-based component into a functional component"
```

**When to use:** During migrations, format changes, or framework changes.

### 3.4 Pattern 4: Completion and Expansion

Let AI complete what you left unfinished:

```typescript
// You started:
interface UserProfile {
  id: string;
  email: string;
  // AI continues: createdAt, updatedAt, role, displayName, etc.
}

// Or in chat:
("Add all fields needed for CRUD operations to this interface");
```

### 3.5 Pattern 5: Explanation and Understanding

Have AI explain code you don’t understand:

```
"What does this regex do: /^(?=.*[A-Z])(?=.*[0-9]).{8,}$/"

"Translate this SQL query into plain English"

"Analyze the time complexity of this function"
```

**When to use:** To understand unfamiliar code, library behavior, or pattern you encounter.

---

## 4. Context Management

The most important limitation of AI at Level 2: the more context it has, the better it works. Managing context well is the most critical skill at Level 2.

### 4.1 What Context Is

AI does not evaluate each message independently — previous messages, open files, and provided references are its “context.” The richer this context is, the more accurate the output becomes.

```
Little context:
"Write a validation function"
→ AI generates something generic, may be unrelated to the project

Rich context:
"Review the User model in this project (src/models/user.py) and
existing validate_email function (src/utils/validators.py).
Write validate_username function using the same pattern.
Username: 3-30 characters, letters/numbers/underscore only."
→ AI generates something project-appropriate and consistent
```

### 4.2 Providing Context in Cursor

In Cursor, the `@` symbol is the fastest way to add context:

```
# In chat:
"Review @user_service.py and add create_order function to
order_service.py using the same pattern"

"Look at @src/models/ folder and write a new Payment model"

"Learn the project based on @README.md, then do this..."
```

**Context types:**

| Symbol      | What It Adds                            |
| ----------- | --------------------------------------- |
| `@file.py`  | Contents of a specific file             |
| `@folder/`  | All files in the folder                 |
| `@web`      | Web search result                       |
| `#codebase` | Entire project (use carefully — costly) |

### 4.3 Balancing Context Amount

Too little context → AI generates things that don’t fit the project
Too much context → Slow, expensive, AI loses focus

**Practical rule:** Provide 1-3 relevant files as context. Do not provide the whole project.

### 4.4 Establishing Context at Session Start

When starting a long work session, orient AI to the project:

```
"I’m currently working on [project name].
Stack: [Python/FastAPI or TypeScript/Next.js etc.]
What I’m doing now: [short explanation]
Relevant files: @relevant_file.py

[Task]"
```

These 3-4 lines increase quality across the entire session.

---

## 5. Code Completion and Inline Generation

### 5.1 Using Line Completion Efficiently

Line completion is the simplest Level 2 feature, but if used poorly it turns into time loss.

**Decision to accept completion:**

Don’t accept completion _immediately_. Read and decide:

```
✅ Accept:
- It correctly generates something you already know how to do
- It is consistent with the rest of the project
- No security vulnerability or error

❌ Reject:
- It does something wrong
- It uses patterns that don’t fit the project
- It generates something you don’t understand (understand first, then decide)
```

**Accept partially:**

In Cursor, with `Ctrl+→` (accept word by word), you can take part of a completion. If the beginning is correct but the ending is wrong, you don’t have to reject everything.

### 5.2 Inline Editing (Cmd+K / Ctrl+K)

Transform selected code directly with AI — without switching to chat:

```python
# Select this code:
for i in range(len(items)):
    process(items[i])

# Cmd+K → "Make this loop Pythonic"
# AI transforms:
for item in items:
    process(item)
```

**Strong use cases:**

```
# On selected code:
"Add type hints to this function"
"Wrap this block with try-except"
"Make this SQL query parameterized"
"Translate Turkish comments to English"
"Make this code more readable"
```

### 5.3 Multi-Line Inline Generation

With Cursor’s Composer feature (Cmd+I), make multi-file changes:

```
# In Composer:
"Add Order model to src/models/order.py.
Create src/repositories/order_repo.py with CRUD operations.
Use the same pattern as existing user_repo.py."
```

This single command changes two files — but review both.

---

## 6. Chat-Based Development

Chat is a more powerful tool than inline completion at Level 2. Its context is richer and directives are more flexible.

### 6.1 When to Use Chat

| Inline completion         | Chat                          |
| ------------------------- | ----------------------------- |
| Short completions         | New function/class generation |
| Predictable continuations | Complex explanations          |
| Pattern tracking          | Multiple related files        |
| Speed-first               | Quality-first                 |

### 6.2 Effective Chat Message Format

```
[Context] + [What you want] + [Constraints]
```

**Examples:**

```
# Weak:
"Write a cache system"

# Strong:
"Look at @config.py and @database.py.
Add a query cache system using Redis.
Cache duration: 5 minutes.
Cache only GET endpoints.
Use the existing dependency injection pattern."
```

```
# Weak:
"Fix this code"

# Strong:
"There is race condition risk in lines 45-67 of
@payment_service.py. Add lock mechanism.
Without breaking existing async structure."
```

### 6.3 Using Chat History

In a long chat session, AI remembers previous messages. Turn that into an advantage:

```
Message 1: "Review User model @user.py"
Message 2: "Now add subscription field to this model"  ← no need to reference again
Message 3: "Write validation function for subscription" ← context is still there
```

But when switching to a new topic, open a new chat — old context will mix with the new topic.

### 6.4 Slash Commands

In Cursor and Copilot, slash commands speed up common tasks:

```
/explain   → Explain selected code
/fix       → Fix the error
/tests     → Write tests
/doc       → Write documentation
/optimize  → Improve performance
```

---

## 7. Troubleshooting and Debugging

### 7.1 Presenting Error Messages Correctly

Giving only the error message to AI is not enough. Use this format:

```
Error:
[full error message and stack trace]

Context:
- What I was trying to do: [short explanation]
- Relevant file: @relevant_file.py
- Last change: [what you changed]

What I want:
1. Explain the cause of the error
2. Suggest a fix
```

**Do not cut stack trace.** Give the full stack trace to AI — it needs the whole trace to see which line caused the error.

### 7.2 Errors AI Cannot Explain

Some error types are hard for AI because they require runtime information:

- Race conditions and timing issues
- Memory leaks
- Environment-difference errors (local vs. production)
- Database-state-dependent errors

In these cases, first inspect logs and gather the situation:

```bash
# Review logs
tail -100 logs/app.log | grep ERROR

# See runtime state
# Query the database
# Inspect network traffic
```

Provide gathered information to AI:

```
"This error occurs only under this condition: [condition]
Log output: [log]
Database state at that moment: [state]
Analyze the cause."
```

### 7.3 Don’t Apply AI Fixes Blindly

AI suggested a fix — before applying, check this:

```
□ Does the fix make sense? (Do you understand it?)
□ Does it break something else?
□ Is it a temporary patch or a real solution?
□ Is the same issue present in similar places?
```

If you don’t understand AI’s suggestion, don’t apply — ask for explanation first:

```
"Before I apply this fix, explain:
- Why will this solution work?
- What exactly was wrong with the previous code?"
```

### 7.4 Error Resolution Loop

```
Error occurred
     │
     ▼
Give full context to AI
     │
     ▼
AI suggested a fix
     │
     ▼
Do you understand the fix?
  ┌──┴──┐
 Yes    No
  │       │
  ▼       ▼
Apply   Ask explanation, then apply
  │
  ▼
Test — fixed?
  ┌──┴──┐
 Yes    No
  │       │
  ▼       ▼
Continue Give again with new information
```

---

## 8. Refactoring and Improvement

### 8.1 Small Refactors

At Level 2, the most efficient use of refactoring is small, focused improvements:

```python
# Mark selected code, Cmd+K:
"Improve this function according to DRY principle"
"Make this if-else chain more readable"
"Define these magic numbers as constants"
"Convert this loop to list comprehension"
```

### 8.2 Naming Improvement

```
# In chat:
"Review function names in @utils.py.
Suggest names that clearly express what they do.
Do not make changes — only list suggestions."
```

Let AI present a list first, choose what you approve, then apply.

### 8.3 Adding Documentation

```
# On selected function:
"Add a docstring to this function:
- What it does
- Parameters and types
- Return value
- Error cases"
```

### 8.4 Avoid Large Refactors

At Level 2, large refactor operations (rewriting an entire module, changing architecture) are risky. AI starts large changes correctly, but when it goes in the wrong direction, it is hard to return.

**Rule:** If a refactor will take longer than 30 minutes at Level 2, split it into parts. Each part should be approved separately.

---

## 9. Effective Communication with AI

At Level 2, how well AI works is largely determined by how you talk to it.

### 9.1 Clarity Pyramid

```
                ┌────────────┐
                │ Constraints│  ← Most influential
                └────────────┘
           ┌──────────────────────┐
           │  Expected output     │
           └──────────────────────┘
      ┌──────────────────────────────┐
      │  Context (file/project/state)│
      └──────────────────────────────┘
  ┌──────────────────────────────────────┐
  │  What you want (task definition)     │
  └──────────────────────────────────────┘
```

The clearer your constraints are, the more accurate the output.

### 9.2 Bad and Good Directive Examples

**General task:**

```
❌ "Write a login system"

✅ "Write an email + password login endpoint.
Return JWT token on successful login.
Compare password with bcrypt.
Return 401 on failed login.
Use existing JWT helper in @auth_utils.py."
```

**Fix:**

```
❌ "Fix this code"

✅ "There is a missing None check in line 34 of @payment.py.
If amount parameter is None, raise ValueError.
Fix only this line."
```

**Explanation:**

```
❌ "What does this do?"

✅ "Explain this decorator’s function and give a real usage
example: @cache(ttl=300)"
```

### 9.3 Iterative Improvement

AI may not produce perfect output on first try. You can improve iteratively — but each step must use a clear directive:

```
# After first generation:
"Good, but there are these issues:
1. Missing error handling — add ValueError case
2. Missing return type hint — add it
Fix only these, don’t touch anything else."

# In next round:
"Now write unit tests for this function."
```

### 9.4 Let It Say “I Don’t Know”

AI should sometimes acknowledge uncertainty instead of generating something wrong. Encourage this:

```
"If you are unsure on this topic or if there are multiple valid
approaches, list alternatives and explain their tradeoffs.
Do not make a random choice."
```

---

## 10. Level 2 Pitfalls

The vast majority of developers moving to Level 2 fall into the same traps.

### 10.1 Trap: Accepting Without Understanding

**Symptom:** AI generates something, it seems to work, you merge it. You don’t know what it does.

**Why it’s dangerous:** When an error occurs, you don’t know what to do. Over time, your system becomes code you don’t understand, not code you wrote.

**Solution:**

```
For every code block you don’t understand, ask first:
"What is this part doing and why did you use this approach?
[code block]"
```

Don’t merge until you understand.

---

### 10.2 Trap: Asking AI for Everything

**Symptom:** You bring even a simple problem you could solve in 5 minutes to AI. You become unable to do anything without AI.

**Why it’s dangerous:** Skills get dull. In a situation where AI access is unavailable, you are helpless.

**Solution:** Try on your own for 10 minutes; if you can’t solve it, ask AI. This limit is artificial but effective.

---

### 10.3 Trap: Expecting Generation Without Context

**Symptom:** You say “write an authentication system” and get something generic that does not fit the project, then say “AI is not good.”

**Reality:** AI guesses without context. Wrong guess → bad output.

**Solution:** Until giving context becomes a habit, add this at the start of every directive: “Look at [relevant file] in this project. Using the same pattern...”

---

### 10.4 Trap: Endless Correction Loop

**Symptom:** AI generates something → you fix it → AI regenerates → you fix again. After 6 rounds it’s still not done.

**Why it happens:** Initial directive was not clear enough. Each correction opens a new ambiguity.

**Solution:** Stop after 3 rounds. Rewrite the directive from scratch, more clearly:

```bash
# Clear chat history (open new chat)
# Rewrite by adding what you learned as constraints:

"[Task] with these constraints:
- [Learned constraint 1]
- [Learned constraint 2]
- [Learned constraint 3]"
```

---

### 10.5 Trap: Security Blindness

**Symptom:** There are security vulnerabilities in AI-generated code, but you don’t notice.

**Common security mistakes in AI-generated output:**

- SQL injection — raw string usage
- Hardcoded secret — API key or password in code
- Unvalidated user input
- Faulty authentication control

**Checklist — for every AI generation:**

```
□ Is user input validated?
□ Are SQL queries parameterized?
□ Is there any hardcoded secret?
□ Is authentication/authorization control implemented?
□ Do error messages leak sensitive information?
```

---

### 10.6 Trap: Poor Commit History

**Symptom:** Meaningless commit messages like “fixed with AI”, “refactor with AI help” accumulate.

**Result:** Git history becomes unreadable. After 3 months, understanding what changed becomes impossible.

**Solution:** Even if AI wrote the code, you write the commit message. Use Conventional Commits format:

```
feat(auth): add JWT refresh token implementation
fix(payment): fixed error when amount is None
refactor(user): migrate to repository pattern
```

---

## 11. Failure Modes and Recovery

### 11.1 Failure Mode: Hallucination

**Symptom:** AI used a non-existent library function, referenced the wrong API endpoint, or explained behavior that does not actually exist.

**Symptom indicators:**

- Imported module cannot be found
- Called function does not exist
- Explanation contradicts documentation

**Recovery:**

```
1. Check official documentation
2. Tell AI: "This function does not exist.
   Find and use the correct API for [library]."
3. Verify AI’s suggested solution with documentation
```

**Prevention:** Instead of asking AI for important library APIs, verify from official documentation. Use AI for generation, not verification.

---

### 11.2 Failure Mode: Context Drift

**Symptom:** In a long chat session, AI “forgets” information you gave at the beginning of the project. It behaves as if it doesn’t know what you discussed earlier.

**Recovery:**

```
1. Open a new chat
2. Provide context again: @relevant_files
3. Continue
```

**Prevention:** Keep long sessions short. Open a new chat when one topic is done. Remember that the context window is limited.

---

### 11.3 Failure Mode: Scope Creep

**Symptom:** You asked for one thing, AI did it but also touched other files; things you added worked fine even without those changes.

**Recovery:**

```bash
# Which files changed?
git diff --stat

# Revert unwanted changes
git checkout -- unwanted_file.py
```

**Prevention:** Add this to every directive: “Only change [X file]. Do not touch any other file.”

---

### 11.4 Failure Mode: No Tests, Error Accumulation

**Symptom:** AI generates quickly, everything seems to work, but over time accumulated errors begin appearing in the system. A testless codebase is fragile.

**Recovery:**

```
1. Identify the problematic module
2. Ask AI to write tests:
   "Write unit tests for src/services/order_service.py.
   Focus especially on edge cases."
3. Run tests, how many fail?
4. Fix failing tests with AI
```

**Prevention:** Testing is not mandatory at Level 2, but it is the biggest obstacle to moving to Level 3. Start the habit now: one simple test for each new function.

---

## 12. Preparing for Transition to Level 3

### 12.1 What Level 3 Is, Why It’s Different

At Level 2, AI is your assistant. You manage, AI completes.
At Level 3, AI is the developer. AI writes, you manage.

Though this difference seems small, practical outcomes are significant:

|               | Level 2           | Level 3                             |
| ------------- | ----------------- | ----------------------------------- |
| **Tool**      | Chat + completion | Agentic (Claude Code, Cursor Agent) |
| **Task size** | Line, function    | Feature, module                     |
| **Review**    | Accept/reject     | Read every diff                     |
| **Testing**   | Optional          | Must start                          |
| **Role**      | Developer         | Manager                             |

### 12.2 Preparation Steps for Level 3

**Step 1 — Switch to Claude Code or Cursor Agent mode:**

```bash
npm install -g @anthropic-ai/claude-code
claude
```

Move beyond single-line completion and start giving commands like “implement this feature.”

**Step 2 — Create CLAUDE.md:**
If you currently use `.cursorrules` or `copilot-instructions.md`, expand it into `CLAUDE.md`. Use the template in the Level 3 guide.

**Step 3 — Set up initial testing infrastructure:**
Moving to Level 3 without test coverage makes review load unbearable. At Level 2, you still read every line; tests are optional because your eyes are the safety net. At Level 3, AI writes whole features — your eyes cannot keep up, and tests become the only reliable signal. Starting to write tests now, even one per new function, builds the habit before you need it.

```bash
# For Python
pytest tests/ -v

# For JavaScript
npm test
```

The goal at this stage is not coverage — it is the habit of asking: "How will I know this works?" before asking AI to write it.

**Step 4 — Try giving larger tasks:**
At Level 2 you say “write this function.” Now try saying “write this module”:

```
"Add notification_service.py to src/services/ folder.
It should be able to send email and SMS notifications.
Use the same pattern as existing user_service.py."
```

If AI can generate this in one go and you can review it, you’re ready for Level 3.

### 12.3 Transition to the Level 3 Guide

The Level 3 guide covers:

- Agentic tool setup and CLAUDE.md configuration
- Diff review system — the manager’s eye
- Breaking large tasks into parts
- Error management and debugging at Level 3
- Level 3 pitfalls and failure modes
- Criteria for moving to Level 4

**[→ Move to Level 3 Guide](../guides/level3-ai-guideline.md)**

---

## 13. Level 2 Maturity Checklist

### Tooling and Setup

- [ ] Chat + completion tool is actively used (Cursor, Windsurf, or Copilot Chat)
- [ ] Core shortcuts are memorized (complete, reject, inline edit, open chat)
- [ ] `.cursorrules` or `copilot-instructions.md` is created
- [ ] Sensitive files are excluded from AI context (`.env`, secrets)

### Core Usage

- [ ] 5 core patterns are applied (boilerplate, pattern continuation, transformation, completion, explanation)
- [ ] Context is added to every directive (`@file`, project info)
- [ ] Constraint-setting habit is established
- [ ] Iterative improvement is used; if it takes more than 3 rounds, directive is reset

### Quality Control

- [ ] No code is merged without understanding
- [ ] Security checklist is reviewed for every AI generation
- [ ] Commit messages are meaningful (not skipped because AI wrote it)
- [ ] Git branch strategy is applied

### Level 3 Preparation

- [ ] Large tasks (module-level) can be assigned
- [ ] Basic testing infrastructure is set up
- [ ] CLAUDE.md or equivalent is created
- [ ] Agentic tool (Claude Code or Cursor Agent mode) is tried

### Red Flags (You’re Still at Level 1)

- You use AI only like a search engine → Use Chat actively
- You reject 80% of suggestions → Give better context
- Your workflow hasn’t changed at all without AI → Make AI mandatory for boilerplate

### Red Flags (There’s a Problem at Level 2)

- You merge without understanding → Ask for explanation, then apply
- Security issues appear → Apply the checklist
- You cannot do anything without AI → 10-minute self-try rule

### Red Flags (You Can Move to Level 3)

- You can assign module-level tasks → Time for Level 3
- You can quickly read and understand AI output → Time for Level 3
- You have test infrastructure and use it → Time for Level 3

---

## Closing Note

Level 2 feels good enough for many developers. You’re fast, efficient, and using AI. This feeling is real — but misleading.

Shapiro’s observation is clear: _“Most AI-native developers are here. And they think they are done here.”_

Level 2 is the waiting room at the door of AI’s real potential. Only one thing is needed to go inside: start giving larger tasks and be ready to review them.

The real gain is ahead.

---

_Prepared based on Dan Shapiro’s “5 Levels” framework._
_Together with Levels 3, 4, and 5 guides, it forms a four-part series._
_Version 1.0_
