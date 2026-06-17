---
name: goal-driven-development
description: Use when implementing features, fixing bugs, refactoring, or doing multi-step coding work. Define verifiable goals, success criteria, and per-step checks before implementation; loop until each goal is verified. Prefer behavior-first tests for behavior changes and regression tests for bugs.
---

# Goal-Driven Development

Define success criteria. Loop until verified.

Goal-Driven Development (GDD) turns vague work into verifiable goals. The point is not ritual; the point is independent progress with evidence. A task is done only when its stated checks pass.

## Core Principle

Every implementation step needs a goal and a verification method.

Weak goal:

```text
Make validation work.
```

Strong goal:

```text
Invalid email returns "Email required" and does not submit the form.
Verify with a regression test that fails before the fix and passes after it.
```

## When to Use

Use GDD for:

- Features
- Bug fixes
- Refactors
- Behavior changes
- Multi-step implementation tasks
- Any task where "done" needs evidence

For tiny mechanical edits, keep the loop lightweight: state the goal, make the change, run the smallest meaningful check.

## The GDD Loop

```text
1. Define the goal
2. Define success criteria
3. Pick the smallest next step
4. Execute the step
5. Verify the step
6. If verification fails, adjust and repeat
7. Stop when success criteria are met
```

Do not treat "I changed the code" as completion. Completion requires verification.

## Transform Tasks into Verifiable Goals

Convert vague requests into checks:

| Request | Goal-driven version |
| --- | --- |
| "Add validation" | "Write tests for invalid inputs, then make them pass." |
| "Fix the bug" | "Write a test that reproduces the bug, then make it pass." |
| "Refactor X" | "Confirm tests pass before and after, then keep behavior unchanged." |
| "Improve UI" | "Define visible changes, implement them, then verify with screenshot/manual check." |
| "Clean this up" | "Name the code smell, make the smallest cleanup, then run affected tests." |

If the task cannot be converted into observable success criteria, ask for clarification before implementing.

## Multi-Step Tasks

For multi-step work, state a brief plan with verification per step:

```text
Goal: [observable outcome]

Success criteria:
- [checkable result]
- [checkable result]

Plan:
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Keep the plan short. The plan is a steering aid, not a ceremony.

## Behavior Changes and Bug Fixes

For behavior changes, prefer test-first verification:

```text
RED: write a focused behavior/regression test
VERIFY RED: run it and confirm it fails for the expected reason
GREEN: implement the smallest change
VERIFY GREEN: run the focused test and related tests
REFACTOR: clean up only after green
```

Why: a test that fails first proves the check can catch the missing behavior or bug. A test written after implementation may only describe what you happened to build.

If test-first is impractical, say why, choose another verification method, and make the tradeoff explicit.

## Good Verification

Use the smallest check that proves the goal:

- Focused unit or integration test
- Regression test for a bug
- Typecheck or lint for structural changes
- Existing test suite for refactors
- Manual UI check or screenshot for visual work
- CLI output, log output, or file diff for tooling work
- Code review checklist for design-only changes

Good verification is specific:

```text
npm test -- validation.test.ts
Expected RED: empty email is accepted, expected "Email required"
Expected GREEN: empty email returns "Email required"
```

Weak verification is vague:

```text
Test it.
Make sure it works.
```

## Test Quality

Tests should verify behavior through public interfaces, not implementation details.

Prefer integration-style tests that exercise real code paths. Avoid tests that only prove mocks were called or private methods exist.

Read when relevant:

- [tests.md](tests.md) - good vs bad behavior tests
- [mocking.md](mocking.md) - when to mock
- [testing-anti-patterns.md](testing-anti-patterns.md) - common test mistakes
- [interface-design.md](interface-design.md) - designing testable interfaces
- [deep-modules.md](deep-modules.md) - small interfaces, deep implementation
- [refactoring.md](refactoring.md) - cleanup candidates after green

## Vertical Slices, Not Horizontal Slices

Do not write all tests first and then all implementation. That outruns your feedback.

Prefer vertical slices:

```text
Goal 1 → verify → implement → verify
Goal 2 → verify → implement → verify
Goal 3 → verify → implement → verify
```

Each step should teach you something before the next step begins.

## Refactoring

For refactors, the goal is behavior preservation.

Use this loop:

```text
1. Run existing relevant tests → verify current behavior is green
2. Make one small refactor → verify tests still pass
3. Repeat
```

Never refactor while the relevant checks are failing unless the task is specifically to fix those checks.

## Completion Report

When finished, report:

```text
Goal: [what outcome you targeted]
Verification:
- [command/check] → [result]
- [command/check] → [result]
Remaining risks: [none, or concise list]
```

If you could not verify the goal, say so directly. Do not present unverified work as complete.
