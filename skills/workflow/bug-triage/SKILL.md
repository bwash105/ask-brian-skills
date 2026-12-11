---
name: bug-triage
description: "Systematic bug diagnosis workflow: reproduce, isolate, root-cause, then fix. Trigger on: 'there's a bug', 'something's broken', 'this isn't working', 'I'm getting an error', 'why is X happening', 'debug this', 'help me fix this issue', 'production error', 'users are seeing X', 'this worked before', 'I broke something'. Runs 5 structured steps: capture → hypothesize → investigate → confirm root cause → surgical fix. Forces root cause confirmation before any fix is written. Produces a structured bug report with root cause + fix summary."
---

# Bug Triage

Brian's 5-step process for diagnosing and fixing bugs. The fix comes last. Root cause comes first.

---

## Step 1: Capture

Lock down what we know before looking at code.

Collect:
- **What happened:** [actual behavior]
- **What was expected:** [intended behavior]
- **Reproduction steps:** [numbered list, if known: "unknown" is valid]
- **Environment:** local / staging / prod, OS, version, browser if relevant
- **When it started:** after a deploy? after a code change? always been broken?
- **Error output:** exact error message, stack trace, log lines; copy verbatim, don't paraphrase

If reproduction steps are unknown, say so explicitly and continue. Don't make them up.

Produce a **Bug Capture**:

```
## Bug Capture

**What happened:** [actual behavior]
**What was expected:** [intended behavior]
**Reproduction steps:**
1.
2.
3.
**Environment:** [local/staging/prod] | [OS] | [version]
**Started:** [after X, or unknown]
**Error output:**
[paste verbatim]
```

---

## Step 2: Hypothesize

Before reading a single line of code, generate hypotheses.

Produce 3–5 ranked hypotheses:

```
## Hypotheses (ranked most → least likely)

1. [hypothesis]: Evidence that would confirm: [X] | Evidence that would deny: [Y]
2. [hypothesis]: Evidence that would confirm: [X] | Evidence that would deny: [Y]
3. [hypothesis]: Evidence that would confirm: [X] | Evidence that would deny: [Y]
```

Pick hypothesis #1 and start there. If evidence denies it, move to #2. Update the list as evidence comes in; hypotheses are not permanent.

---

## Step 3: Investigate

Follow the evidence. Don't fix yet.

Rules:
- Start with the most likely hypothesis
- Read relevant code, logs, or error output; look for confirmation or denial
- Update the hypothesis list as evidence accumulates
- If a hypothesis is denied, cross it out and move to the next
- Never jump to a fix before root cause is confirmed

Keep a running investigation log:

```
## Investigation Log

- Read [file]: [what was found, how it updates the hypothesis]
- Checked [log/error]: [what it confirms or denies]
- Hypothesis 1 denied because [X]: moving to hypothesis 2
```

If new evidence suggests a hypothesis not on the original list, add it and rank it.

---

## Step 4: Confirm Root Cause

Don't move to the fix until root cause is locked.

State the root cause as **one clear sentence**:

```
## Root Cause

[One sentence stating exactly what is wrong and why it causes the observed behavior.]

**Why this causes the bug:** [2-3 sentence explanation of the causal chain]

**Related bugs (same root cause, different surface):**
- [if any: flag them]
```

If root cause can't be confirmed with available evidence, say so. Don't guess. Identify what additional information is needed.

---

## Step 5: Fix

Surgical. Smallest change that fixes the root cause.

Rules:
- Fix the root cause, not the symptom
- No refactoring unless the refactor is required to fix the bug
- If a cleanup is warranted, note it as a follow-up; don't do it now
- Verify the fix resolves the acceptance condition from Step 1

Produce a **Fix Summary**:

```
## Fix Summary

**Root cause:** [one sentence]

**Fix applied:**
- [file changed]: [what changed and why]

**Verification:**
- [ ] [specific check that confirms the bug is resolved]
- [ ] [regression check: adjacent behavior still works]

**Follow-up (if any):**
- [cleanup PR, related bug, tech debt surfaced during investigation]
```

---

## Anti-patterns: never do these

- Jumping to a fix before Step 4 is complete
- Fixing the symptom instead of the root cause (e.g., catching an error instead of finding why it's thrown)
- Refactoring unrelated code during a bug fix
- Paraphrasing error messages instead of reading them verbatim
- Assuming root cause based on intuition: confirm with evidence

---

## Output at each step

| Step | Artifact |
|------|----------|
| Capture | Bug Capture doc |
| Hypothesize | Ranked hypothesis list |
| Investigate | Investigation log with evidence trail |
| Confirm | Root Cause statement |
| Fix | Fix Summary with verification checklist |
