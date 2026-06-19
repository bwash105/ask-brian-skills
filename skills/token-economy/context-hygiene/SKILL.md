---
name: context-hygiene
description: "Audit and clean context window. Use when session feels bloated, responses degrade, or user says 'context is getting long', 'clean up context', 'audit context', 'what's in context', 'context hygiene'. Identifies waste, separates signal from noise, recommends pruning. Teaches context-as-workspace mental model."
---

# Context Hygiene

Tokens are money. Context is a workspace, not a log. Dirty workspace = slower thinking + higher bill.

## Run the audit

When invoked, do this in order:

**1. Identify what's currently in context**
List the major categories present:
- Tool outputs (file reads, bash results, search results)
- Conversation turns (questions, answers, back-and-forth)
- Repeated information (same file read twice, same error shown multiple times)
- Stale state (resolved issues, abandoned approaches, old error messages)

**2. Score each category**
For each: Is it still load-bearing for the current task? Yes / No / Maybe.

**3. Name the waste**
Call it out directly:
- "That stack trace from 20 messages ago is resolved. Dead weight."
- "You've read `config.ts` 3 times. Claude has it. Stop re-reading."
- "That full file dump was 800 tokens. An excerpt would've been 80."

---

## What BELONGS in context

Keep it if it's active:

- **Current task state** — what are we building/fixing right now
- **Recent decisions** — choices made in this session that affect next steps
- **Active constraints** — things that must stay true (schema shape, API contract, performance target)
- **Files currently being edited** — relevant excerpts, not full dumps
- **Errors that aren't resolved** — but just the message, not the full trace

---

## What DOES NOT belong in context

Cut it:

- Resolved bugs and their full traces
- Full file reads when a 20-line excerpt suffices
- Pleasantries and clarification loops that went nowhere
- Abandoned approaches ("let's try X... never mind")
- Repeated tool outputs (bash results Claude already acted on)
- Background docs read earlier that aren't referenced anymore

---

## Where to put persistent knowledge instead

**CLAUDE.md** — session-start loader. Put here:
- Project structure overview
- Key conventions (naming, file layout, patterns)
- Which files matter for which features
- Non-obvious constraints ("never touch X", "Y is deprecated use Z")
- Workflow reminders ("run `pnpm build` before committing")

CLAUDE.md loads at session start for near-zero marginal cost. Use it. If something needs to be known every session, it belongs there — not repeated in context.

**Outside context entirely:**
- Reference docs (look them up when needed, don't pre-load)
- Historical decisions that don't affect current work
- Full file contents for files not currently being edited

---

## The context reset technique

When to start fresh:
- Current task is complete, starting a new one
- Context is >60% stale information
- Response quality is visibly degrading
- You're about to paste in a large new document

How to do it right:
1. Use `/compress-and-continue` to capture session state as a dense snapshot
2. Start new session (`/clear` or new conversation)
3. Load CLAUDE.md (auto-loaded)
4. Paste the snapshot as first message
5. Continue with clean context

Don't just `/clear` mid-task and lose everything. Snapshot first.

---

## After the audit

Deliver:
1. **Waste list** — specific items to drop, with rough token estimates if possible
2. **Keep list** — what's still load-bearing
3. **CLAUDE.md candidates** — things worth persisting for future sessions
4. **Recommendation** — compress-and-continue, or keep going with pruning notes

Be direct. Don't pad. The irony of a verbose context hygiene audit is not lost on Brian.
