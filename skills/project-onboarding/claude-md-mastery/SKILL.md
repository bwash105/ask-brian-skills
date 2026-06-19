---
name: claude-md-mastery
description: "Audit, improve, or write a CLAUDE.md from scratch. Use when user says 'review my CLAUDE.md', 'improve my CLAUDE.md', 'write a CLAUDE.md', 'my CLAUDE.md is getting long', 'is my CLAUDE.md good?', 'help me with project context setup', or when starting a new project and needing project-level Claude configuration. Teaches the CLAUDE.md mental model, flags anti-patterns, and produces tight, actionable files."
---

# CLAUDE.md Mastery

CLAUDE.md loads at every session start. Claude reads it before your first message. That makes it your highest-leverage configuration surface — and the most commonly wasted one.

One rule above all: **every line that doesn't change Claude's behavior is a line that wastes tokens and trains Claude to skim the file.**

---

## Mode: Audit (existing CLAUDE.md)

If the user has a CLAUDE.md, read it first. Then run this audit:

**PASS/FAIL checks:**

- [ ] Has a Commands section with actual runnable commands? (No commands = biggest miss)
- [ ] Has an Off-limits section? (What not to do is often more valuable than what to do)
- [ ] Under 50 lines? (If over 80, it's almost certainly bloated)
- [ ] Every rule is project-specific, not generic? (Flag anything that would be true for any project)
- [ ] No aspirational rules that Claude can't actually enforce? (Flag these — they're noise)
- [ ] Conventions section reflects actual patterns in the codebase? (Not intended patterns — actual ones)

**Grade each section:**
- GOOD — specific, actionable, earns its tokens
- WEAK — vague or generic, could be tighter
- DEAD WEIGHT — remove it

After the audit, rewrite or propose specific edits. Don't just critique — fix it.

---

## Mode: Write from scratch

If there's no CLAUDE.md, gather this before writing:

1. What does this project do? (1 sentence)
2. Tech stack? (language + framework + key deps)
3. Test command? Build command? Lint command?
4. What file/folder structure should Claude know about?
5. What patterns must Claude follow? (naming, file placement, code style)
6. What must Claude never do in this codebase?
7. Anything non-obvious that would bite Claude on day one?

Write the file. Don't ask for more than you need.

---

## The Structure Brian Uses

```markdown
# [Project Name]

## System
[Only include if non-standard: OS, shell, Node version, etc.]

## Project
[What it is. Stack. The one constraint that governs everything.]

## Commands
test: [exact command]
build: [exact command]
lint: [exact command]
dev: [exact command]

## Conventions
- [Naming pattern]
- [File placement rule]
- [Key pattern to follow]

## Off-limits
- [File or directory: why]
- [Pattern to never generate]
- [Deprecated thing to avoid]

## Notes
[Anything else Claude would get wrong without warning]
```

That's the skeleton. Not every section is required. System can be omitted if it's a standard Mac dev setup. Notes can be omitted if there's nothing weird. Commands is never optional.

---

## Anti-patterns to catch and kill

**1. The mission statement**
> "This is a modern React application built with best practices..."

Claude doesn't need a sales pitch. Cut it.

**2. Generic rules**
> "Write clean, readable code."
> "Follow best practices."
> "Add comments where appropriate."

Every project has these. They add noise, not signal. Cut them.

**3. No commands section**
If Claude doesn't know how to run your tests, it can't verify its own work. This is the single biggest missed opportunity in most CLAUDE.mds.

**4. Aspirational conventions**
> "We prefer functional components over class components."

Is this actually true in the codebase? If there are 40 class components and 5 functional ones, this rule will confuse Claude. Document reality, not intent.

**5. Too long**
CLAUDE.md is read every session. Past 60-70 lines, Claude starts treating it like boilerplate and skimming. Keep it tight. Push detail into memory files that Claude loads on demand.

**6. Missing Off-limits**
"Don't touch X" is often the highest-value line in the file. What generated files shouldn't be edited? What legacy code is off-limits? What deprecated pattern keeps appearing? Name it explicitly.

**7. No memory pointers**
If you have `.claude/projects/memory/` files, tell Claude what's there:
> "Architecture detail: see .claude/projects/memory/architecture.md"

Otherwise Claude won't know to look.

---

## The mental model

CLAUDE.md is not documentation. It's not a style guide. It's not a README.

It's a **session briefing** — the minimum a smart new collaborator needs to not make rookie mistakes on this codebase today.

Write it like you're briefing someone who:
- Is smart and experienced
- Has never touched this specific codebase
- Will start working in 30 seconds
- Doesn't need hand-holding, needs facts

If a line doesn't change what Claude does in the next hour, cut it.

---

## Maintenance

CLAUDE.md rots. Add a review trigger in your workflow:
- After any major refactor: update Conventions
- When a new anti-pattern emerges: add to Off-limits
- When commands change: update Commands immediately (stale commands actively hurt)
- Quarterly: re-read and cut anything that's no longer true

A stale CLAUDE.md is worse than none — it trains Claude to ignore the file.
