# Development Workflow

A four-stage workflow for building features with confidence.

## 1. Plan (`/plan`)

Start every non-trivial task here. The planning stage gathers requirements, analyses the existing codebase for patterns and context, proposes solutions, and produces a concrete implementation plan.

**When to use:** New features, architectural changes, multi-file refactors, anything where the approach isn't immediately obvious.

**Output:** A step-by-step project plan with specific implementation details, agreed with the developer before any code is written.

## 2. Critique (`/critique`)

Challenge the plan before committing to it. The critique stage pressure-tests your design by questioning assumptions, identifying what could break at scale, and raising the concerns an experienced engineer would.

**When to use:** After planning, before implementation. Especially valuable for architectural decisions, new patterns, or anything touching shared infrastructure.

**Output:** A list of risks, questionable assumptions, and potential improvements. Fold findings back into the plan.

## 3. Implement & Review (`/review`)

Build the feature, then review the code across four categories:

- **Security** — injection, SSRF, path traversal, secret leakage, missing auth
- **Resilience** — missing timeouts, unbounded allocations, no cleanup/shutdown
- **Correctness** — bugs, race conditions, wrong types, dead code
- **Consistency** — mixed patterns, naming, logging styles, error formats

Each issue is reported with severity, file:line, description, and fix.

**When to use:** After implementation, before testing. Run once, fix issues, then run a final review pass to confirm everything is clean.

**Output:** A clean codebase with all issues addressed.

## 4. Test (`/code-qa`, `/code-test`)

Run code quality checks and the test suite against the finished work.

- `/code-qa [project]` — linting, static analysis, code style fixes
- `/code-test [project]` — full test suite

Both accept an optional project name. If omitted, the project is inferred from conversation context.

**When to use:** After review, before committing. Both should pass cleanly.

**Output:** Green tests and clean code quality checks, ready to commit and push.

## Summary

```
/plan  →  /critique  →  build  →  /review  →  /code-qa  →  /code-test  →  commit
```

Each stage catches different classes of problems. Planning prevents wasted effort. Critique prevents bad design. Review prevents bugs. Tests prevent regressions.
