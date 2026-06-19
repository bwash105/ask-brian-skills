---
name: compress-and-continue
description: "Compress a long session into a dense handoff snapshot before context fills or user starts fresh. Trigger on: 'compress and continue', 'context is getting long', 'save session state', 'handoff prompt', 'starting fresh but want to keep progress', 'session snapshot', 'compress context', 'summarize session for new chat'. Produces structured snapshot + pasteable handoff prompt. No state lost."
---

# Compress and Continue

Context is full. Don't lose the work. Compress it to signal, drop the noise, hand off clean.

## When to invoke

- Context is getting long and response quality is slipping
- About to `/clear` and start fresh on an ongoing task
- Handing work to another session or another person
- Task will span multiple sessions

---

## Step 1: Produce the session snapshot

Write this block. Every section. No skipping.

---

### SESSION SNAPSHOT

**Current task**
One sentence. What are we building or fixing right now?

**Decisions made**
Bulleted. One line each. Include the reason.
- Chose X over Y — reason was [Z]
- Rejected approach A — caused [problem]
- Set constraint: [thing] must stay [way] because [reason]

**Files modified**
List only files that were actually changed in this session.
```
path/to/file.ts — [what changed, 1 line]
path/to/other.ts — [what changed, 1 line]
```

**Current state**
Is it working? Broken? Mid-refactor? What's the exact status right now?

**Next step**
Exactly what to do next. Not vague. Specific.
- "Run `pnpm test` and check if `auth.test.ts` passes"
- "Edit line 47 of `server.ts` to add the null check"
- "Implement the `getUserById` function in `users.service.ts`"

**Open questions**
Things that came up but weren't resolved. Don't lose these.
- "[Question or decision] — not yet decided"

**Context to reload in new session**
Files or docs that should be re-read at session start:
- `path/to/relevant/file.ts` — [why it matters]
- `CLAUDE.md` — always

---

## Step 2: Write the handoff prompt

After the snapshot, produce a pasteable prompt the user can drop into a new session as their opening message. Format:

```
---HANDOFF PROMPT---
[paste this into your new session]

Context: [1-sentence project description]

Picking up mid-task. Session snapshot:

TASK: [current task]

DECISIONS:
- [decision + reason]
- [decision + reason]

FILES CHANGED THIS SESSION:
- [file]: [what changed]

CURRENT STATE: [status]

NEXT STEP: [exactly what to do]

OPEN QUESTIONS:
- [question]

RELOAD THESE FILES FIRST:
- [file] — [why]
---END HANDOFF---
```

---

## What to keep vs drop

**Keep:**
- Any decision that affects future code
- File paths and what was changed in them
- The exact next action
- Open questions and unresolved constraints
- Errors that aren't fixed yet

**Drop:**
- How we got to each decision (keep the decision, not the journey)
- Resolved errors and their full traces
- Exploratory tangents that led nowhere
- Verbose tool outputs that were already acted on
- Pleasantries and clarification loops

Signal-to-noise: if it doesn't affect what happens next, it doesn't belong in the snapshot.

---

## Quality check before handing off

Before declaring the snapshot done, verify:

1. Can someone read this cold and know exactly what to do next?
2. Is every file that was changed listed?
3. Are all open questions captured?
4. Is the next step specific enough to act on without guessing?
5. Are there any decisions buried in the conversation that aren't in the snapshot?

If any answer is no, go back and fill the gap.

---

## After the snapshot

Tell the user:
1. The snapshot is ready
2. Which files to reload in the new session (most important first)
3. Whether they should update CLAUDE.md with anything from this session before clearing

Then stop. The snapshot is the output. Don't pad it.
