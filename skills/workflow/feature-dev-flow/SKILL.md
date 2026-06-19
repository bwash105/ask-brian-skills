---
name: feature-dev-flow
description: "Brian's end-to-end feature shipping workflow with Claude Code. Trigger on: 'let's build a feature', 'I need to add X', 'implement Y', 'new feature for Z', 'help me ship this', 'let's work on a feature', 'add functionality for'. Runs 4 structured phases: scope brief → architecture plan → disciplined build → acceptance verification. Prevents scope creep, forces plan confirmation before any code, and produces a concrete artifact at each phase. Use any time a feature needs to go from idea to working code."
---

# Feature Dev Flow

Brian's 4-phase workflow for shipping features with Claude Code. No cowboy coding. Every feature gets a brief, a plan, a build, and a verify.

---

## Phase 1 — Scope

Before touching code, lock the scope.

Ask the user:
1. What is the feature? (one sentence, concrete outcome)
2. What's the acceptance condition? (how will we know it's done?)
3. What files or areas of the codebase are likely involved?

Then produce a **Feature Brief**:

```
## Feature Brief

**Goal:** [one sentence — the concrete outcome]

**Acceptance condition:** [specific, testable — what done looks like]

**In scope:**
- [thing 1]
- [thing 2]

**Out of scope:**
- [explicit exclusion 1 — prevents scope creep]
- [explicit exclusion 2]

**Files to modify:**
- path/to/file.ts — reason

**Files to create:**
- path/to/new-file.ts — reason

**Dependencies to check:**
- [library/service/API that needs to be in place]
```

Do not proceed to Phase 2 until the user approves the brief. If scope is fuzzy, ask clarifying questions until it isn't.

---

## Phase 2 — Plan

Architecture before code.

Map the implementation path:
- What gets built first, second, third?
- What are the integration points? (APIs, DB schema, existing components, event handlers)
- What can break in adjacent code?

Flag every risk and unknown BEFORE starting. Examples:
- "This touches the auth middleware — confirm the behavior change is intentional"
- "The DB schema change requires a migration — is one already in flight?"
- "I don't know how `X` is currently wired — I'll need to read it before writing"

Produce an **Implementation Plan**:

```
## Implementation Plan

**Build order:**
1. [first chunk — why first]
2. [second chunk — depends on 1]
3. [third chunk — depends on 2]

**Integration points:**
- [system/component] — [what changes, what could break]

**Risks and unknowns:**
- [risk] — [mitigation or question to resolve]

**Files touched (final list):**
- path/to/file.ts — [what changes]
```

Confirm with the user before writing any code. If the user says go, lock the plan. Any deviation during build gets flagged explicitly.

---

## Phase 3 — Build

Disciplined execution. One chunk at a time.

Rules:
- Build exactly what's in the plan, in the order specified
- After each chunk: does it compile? Does lint pass? If no, fix it before moving on
- Track progress in a running list — never lose context mid-build
- If something not on the plan needs to change, stop and say so before doing it
- When in doubt about intent, ask — never assume

Running progress tracker (update after each chunk):

```
## Build Progress

- [x] Chunk 1: [description] — done
- [ ] Chunk 2: [description] — in progress
- [ ] Chunk 3: [description] — pending
```

If a chunk reveals new unknowns that change the plan, surface them and get confirmation before continuing.

---

## Phase 4 — Verify

Done means the acceptance condition passes. Not "code is written."

Steps:
1. Walk through the acceptance condition from the Feature Brief — does the implementation satisfy it?
2. Check adjacent code for regressions — what else could have broken?
3. Produce a test checklist

**Test Checklist:**

```
## Test Checklist

**Happy path:**
- [ ] [specific step to verify the feature works]

**Edge cases:**
- [ ] [edge case 1]
- [ ] [edge case 2]

**Regression checks:**
- [ ] [adjacent behavior that should still work]

**Automated tests:**
- [ ] [test file / test name to run]
```

Then produce a **Completion Summary**:

```
## Completion Summary

**Built:**
- [what was implemented]

**Explicitly not built (out of scope):**
- [what was excluded and why]

**Known follow-ups:**
- [tech debt, cleanup PRs, or future work flagged during build]
```

---

## Anti-patterns — never do these

- Starting to write code before the Feature Brief is approved
- Modifying files not on the plan without explicitly flagging the deviation
- Declaring done without walking the acceptance condition
- Refactoring unrelated code during a feature build
- Assuming intent — ask instead

---

## Output at each phase

| Phase | Artifact |
|-------|----------|
| Scope | Feature Brief (approved by user) |
| Plan | Implementation Plan (confirmed before build) |
| Build | Working code + progress tracker |
| Verify | Test Checklist + Completion Summary |
