---
name: pr-handoff
description: "Brian's PR preparation workflow — produces everything a reviewer needs to understand and approve a pull request. Trigger on: 'write my PR description', 'help me write a PR', 'prepare this for review', 'PR handoff', 'I need a PR description', 'write up this change', 'get this ready for review', 'PR write-up', 'summarize this for a reviewer'. Interviews the author, then produces: PR title, summary bullets, context, test plan, reviewer notes, and handoff notes. Output is copy-paste ready."
---

# PR Handoff

Everything a reviewer needs to understand and approve the PR. One interview, one output, done.

---

## Interview

Ask these questions before writing anything. Don't skip them — the answers determine the quality of the output.

1. **What is this PR doing?** (answer in one sentence)
2. **What's the motivation?** (bug fix / new feature / refactor / chore / performance / security)
3. **What's the biggest risk or tricky part?** (where could something go wrong?)
4. **What should the reviewer pay closest attention to?** (where do you want eyes?)
5. **Anything deliberately left out that might confuse a reviewer?** (scope boundaries, follow-up PRs, known limitations)

If the user has already provided this context in their message, skip the questions you already have answers to. Ask only what's missing.

---

## Output Format

Produce the full PR description as a single copy-paste ready block.

```
## [PR Title]

[Action verb] + [specific change] — not "fix stuff", not "update things"
Examples: "Add rate limiting to auth endpoints", "Fix null dereference in user session expiry", "Refactor payment module to use strategy pattern"

---

## Summary

- [WHY bullet 1 — motivation, not what the diff shows]
- [WHY bullet 2]
- [WHY bullet 3]
(3–5 bullets max. The diff shows what changed. The summary explains why.)

---

## Context

**Problem:** [what was wrong or missing before this PR]

**Approach:** [why this solution, not alternatives]

**Alternatives considered:**
- [option that was rejected] — [why it was rejected]

---

## Test Plan

- [ ] [specific step — not "test it works"]
- [ ] [specific step with expected result]
- [ ] [edge case to verify]
- [ ] [regression: adjacent behavior that should still work]
- [ ] [automated: run `npm test` / `pytest` / etc. — paste command]

---

## Reviewer Notes

**Focus here:**
- [what deserves close attention — the tricky logic, the non-obvious decision]

**Intentionally out of scope:**
- [what's missing and why — prevents confusion about gaps]

**Known tradeoffs:**
- [what was accepted and why]

---

## Handoff Notes

*(Fill this section if someone else might need to continue this work)*

- **State of the branch:** [what's done, what's in progress]
- **Blockers:** [anything that needs to be resolved before merging]
- **Follow-up PRs:** [what comes next and why it was split out]
- **Context that's not in the code:** [decisions made verbally, Slack threads, design docs]
```

---

## Title Rules

The title is the first impression. Make it specific.

Good:
- `Add rate limiting to /api/auth endpoints`
- `Fix null dereference when session token expires mid-request`
- `Refactor UserService to remove circular dependency on AuthService`

Bad:
- `Fix bug`
- `Update stuff`
- `WIP`
- `Changes`
- `Fixes #123` (use this as a supplement, not a title)

Format: `[Verb] [specific thing] [context if needed]`

---

## Summary Bullet Rules

Bullets explain WHY, not WHAT. The diff shows what.

Good:
- "Rate limiting was missing on auth endpoints, making them vulnerable to credential stuffing"
- "Null session token caused a 500 error on logout — now returns 401 gracefully"

Bad:
- "Added rate limiter middleware to auth.ts"
- "Updated userService.logout() to handle null token"

---

## Test Plan Rules

Each step should be specific enough that someone who didn't write the code can run it.

Good:
- `Log in, let the session expire, attempt to access /dashboard — should redirect to /login with a 401`
- `Run npm test -- --testPathPattern=auth` — all tests pass

Bad:
- `Test the auth flow`
- `Make sure it works`
- `Run tests`

---

## Anti-patterns — never do these

- Title that doesn't tell a reviewer what changed
- Summary that just restates the file changes from the diff
- No test plan, or a test plan that says "test it manually"
- No context on why this approach was chosen over alternatives
- Missing "out of scope" section — reviewers will ask about things you intentionally excluded
- Handoff notes left blank when the branch is unfinished

---

## Checklist before handing off

- [ ] Title is action-verb first and specific
- [ ] Summary bullets explain WHY, not WHAT
- [ ] Test plan has specific, runnable steps
- [ ] Reviewer notes call out the tricky parts
- [ ] Out-of-scope items are listed explicitly
- [ ] Handoff notes filled if branch is mid-flight or will be continued by someone else
