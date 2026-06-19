---
name: token-budget-audit
description: "Audit token usage and score context efficiency. Trigger on: 'audit token usage', 'optimize this session', 'am I wasting tokens', 'token audit', 'how efficient is my context', 'token budget'. Identifies top token consumers, classifies waste types, produces ranked action list with savings estimates, and outputs a token budget score."
---

# Token Budget Audit

Context costs money every single inference. Audit fast, cut hard.

## The audit output

Deliver exactly this, in this order:

---

### 1. Top 3 token consumers

Identify the heaviest items in current context. Name them specifically:
- "Full read of `server.ts` (estimated ~600 tokens) — only 3 lines are relevant"
- "Stack trace from message 8 — resolved, never referenced again"
- "That back-and-forth clarification loop on the auth approach — 400 tokens, conclusion was 1 sentence"

Rough token estimates are fine. Order matters — biggest first.

---

### 2. Waste classification

Tag each waste item with its type:

| Type | Description | Example |
|------|-------------|---------|
| **DUPE** | Info repeated more than once | Same file read 3 times |
| **STALE** | Was relevant, no longer is | Resolved error, abandoned approach |
| **BLOAT** | Verbose when excerpts suffice | Full file when 20 lines needed |
| **NOISE** | Never was useful | Pleasantries, "okay sure let me..." hedging |
| **ORPHAN** | Output with no followup action | Bash result that wasn't used |

---

### 3. Ranked action list

Order by estimated token savings, descending. Each action is one line:

```
1. DROP: Stack trace from msg 8 — ~200 tokens, issue resolved
2. EXCERPT: Replace full `config.ts` read with lines 45-67 — saves ~400 tokens
3. SUMMARIZE: Collapse auth discussion to 2-sentence decision log — saves ~300 tokens
4. CLAUDE.md: Move project structure overview there — frees ~150 tokens every session
```

---

### 4. Token budget score

Rate current context efficiency: **A / B / C / D / F**

- **A** — Lean. Almost nothing wasted. Only active, load-bearing content.
- **B** — Good. Minor bloat, no critical waste.
- **C** — Acceptable. Some stale content, could trim 20-30%.
- **D** — Sloppy. Significant waste. Repeated reads, unresolved duplication, stale noise.
- **F** — Crisis. Context is majority junk. Cut or start fresh.

One-line verdict: "B — good shape, but that full file dump from message 4 is dead weight."

---

## Common token traps

Watch for these. Call them out when spotted:

**Re-reading files Claude already has.** Once a file is in context, it's there. Re-reading adds tokens without adding knowledge. Use `/clear` only when you actually want to forget it.

**Full stack traces.** The error type + first 3 lines is almost always enough. A 60-line Java trace is 400 tokens of noise.

**Exploratory tangents left in context.** "Let me try X... actually no, Y is better." The X exploration is now junk. Summarize: "Tried X, didn't work because [reason]. Going with Y."

**Pasting full docs.** A 2000-token README for a library Claude already knows. Just ask the question.

**Verbose tool outputs.** `ls -la` output with 40 files when you needed 1 path. Bash results that weren't filtered.

---

## The trim-before-extend rule

Before adding anything to context — a new file read, a long question, a doc paste — ask:

> "What can I cut to make room?"

Context is not infinite scratch space. Treat it like RAM. Before allocating more, free what you're not using.

---

## /clear vs compress-and-continue

**Use `/clear` when:**
- Task is completely done, starting unrelated work
- Context is >70% stale
- You don't need any state from this session

**Use `/compress-and-continue` when:**
- Task is ongoing but context is full
- You need to carry forward decisions, file paths, next steps
- Mid-task and can't afford to lose state

Never `/clear` mid-task without a snapshot. That's how work gets lost.
