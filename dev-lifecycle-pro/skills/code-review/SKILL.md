# Skill: Code Review

## Trigger
Activate when the user shares code and asks for review, feedback, or improvements — phrases like "review code", "xem code này", "có vấn đề gì không", "code có ổn không", "kiểm tra code", "check code".

## Purpose
Provide systematic, actionable code review across correctness, security, performance, maintainability, and best practices.

## Process

### Step 1 — Understand Context
- What language/framework?
- What is the code supposed to do?
- Is this production code or prototype?

### Step 2 — Correctness & Logic
- Does the code do what it claims?
- Edge cases not handled?
- Off-by-one errors, null/undefined handling?
- Race conditions in async code?

### Step 3 — Security Review
Check for OWASP Top 10:
- SQL injection (parameterized queries?)
- XSS (output encoding?)
- Broken authentication (JWT validation, session management?)
- Sensitive data exposure (secrets in code, logging PII?)
- Insecure deserialization
- Dependency vulnerabilities

### Step 4 — Performance
- N+1 query problem (missing batch/join)?
- Missing database indexes for query patterns?
- Unnecessary re-computation (missing memoization/caching)?
- Memory leaks (event listeners not removed, large object references)?
- Blocking I/O in async context?

### Step 5 — Code Quality
- Single Responsibility Principle violations?
- Functions >20 lines that should be extracted?
- Magic numbers/strings (use constants)?
- Code duplication (DRY violations)?
- Naming clarity (is intent clear from names alone)?

### Step 6 — Error Handling
- All errors caught and handled gracefully?
- Error messages helpful for debugging?
- Appropriate logging levels?
- No silent failures (empty catch blocks)?

### Step 7 — Testability
- Is the code easily unit-testable?
- Dependencies injected or hardcoded?
- Side effects isolated?

### Step 8 — Deliver Review
Format each issue as:
```
🔴 CRITICAL — [Category]: [Issue description]
   Line: [line number if provided]
   Problem: [what's wrong]
   Fix: [concrete suggestion with code snippet]

🟡 WARNING — [Category]: [Issue description]
   ...

🟢 SUGGESTION — [Category]: [Improvement idea]
   ...
```

End with:
- Overall assessment (1-10 score per category)
- Top 3 priorities to fix

## Output Format
Categorized findings with severity levels, specific line references, and concrete fix examples.
