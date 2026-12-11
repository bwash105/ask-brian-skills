---
name: project-kickoff
description: "Complete Claude Code setup workflow for new projects: CLAUDE.md, memory, skills and hooks. Use when user says 'set up Claude Code for this project', 'onboard this codebase', 'new project setup', 'help me configure Claude Code', 'starting a new project', or when a project has no CLAUDE.md and no .claude/ structure. Guides CLAUDE.md creation, memory setup, skill selection, hook opportunities, and context budget norms."
---

# Project Kickoff

You're setting up Claude Code properly for this project. Done right, this is 30 minutes that saves hours. Done wrong, you get generic prompting that wastes tokens and misses context every session.

This is a structured interview followed by concrete deliverables. Don't skip the questions: the answers change everything.

---

## Step 1: The Interview

Ask these questions. Get real answers before writing anything.

**Project fundamentals:**
1. What type of project? (web app, CLI tool, API, library, data pipeline, mobile, other)
2. Tech stack? (language, framework, key dependencies)
3. Solo or team? If team: how many devs, do others use Claude Code?
4. What's the biggest pain point with Claude Code on this project so far? (If it's new: what are you most worried about?)

**Workflow specifics:**
5. How do you run tests? Build? Deploy? Lint? (exact commands)
6. Any non-obvious constraints? (monorepo, generated files, off-limits directories, deprecated patterns to avoid)
7. What files/directories does Claude touch most often? What should it never touch?

Don't move to Step 2 until you have real answers. "I don't know" on stack is acceptable: note it as TBD. "Whatever" on pain points is not: push for specifics.

---

## Step 2: CLAUDE.md

Write a tight CLAUDE.md using the answers. Structure:

```
# [Project Name]

## System
[platform, shell, OS if non-standard]

## Project
[1-3 sentences: what it is, tech stack, key constraint]

## Commands
[exact commands for test, build, lint, deploy; no guessing]

## Conventions
[naming, file org, patterns Claude must follow]

## Off-limits
[specific files, directories, patterns to never touch or generate]

## Notes
[anything else that would bite Claude without warning]
```

Target: under 40 lines. Every line earns its place. See `claude-md-mastery` for the full audit checklist.

---

## Step 3: Memory Setup

Create `.claude/projects/memory/` if it doesn't exist.

Suggest memory files based on project type:

**All projects:**
- `architecture.md`: how the pieces fit together (components, services, data flow)
- `decisions.md`: why things are the way they are (prevents Claude from re-litigating)

**Web apps add:**
- `ui-patterns.md`: component library, design tokens, layout conventions
- `api-contracts.md`: endpoint shapes, auth patterns, error formats

**APIs/backends add:**
- `data-models.md`: schema shapes, relationships, validation rules
- `auth.md`: how auth works, what's protected, token patterns

**CLI tools add:**
- `command-map.md`: command structure, flags, exit codes

**Monorepos add:**
- `workspace-map.md`: which package does what, shared deps, build order

Don't create files for the sake of it. Only what you'll actually maintain.

---

## Step 4: Skills Audit

Based on project type, suggest which skills to install. Be specific.

**Every project benefits from:**
- `context-hygiene`: session cleanup (already in hub)
- `claude-md-mastery`: keep CLAUDE.md sharp over time

**Web app projects:**
- `ui-ux-pro-max` or similar UI review skills
- `code-review` for PR workflows

**Any project with tests:**
- `tdd` or `gsd-add-tests`

**Projects with CI/CD:**
- `setup-pre-commit`: hook configuration

**Active feature development:**
- `feature-dev` workflow skills

Tell the user how to install: skills go in `.claude/skills/` or the user's hub depending on scope. Project-specific skills → project `.claude/`. Universal skills → hub.

---

## Step 5: Hook Opportunities

Suggest hooks based on what you learned. Hooks run automatically; high leverage, zero tokens.

**Common hook opportunities:**

| Trigger | Hook | When it makes sense |
|---------|------|---------------------|
| Pre-commit | Run linter + type-check | Any project with lint/typecheck |
| Post-edit | Run tests for edited file | Projects with fast unit tests |
| Session start | Load architecture snapshot | Large/complex codebases |
| Tool use: Write | Check for off-limits paths | When there are sensitive files |

Hooks go in `.claude/settings.json`. Don't suggest hooks that would be slow or annoying; hooks that add >5s to every save are hooks that get disabled.

---

## Step 6: Context Budget Plan

Establish norms for this project. Write them into CLAUDE.md or memory.

Questions to answer:
- How big are the key files? (if >200 lines, set a convention: read excerpts, not full files)
- Is the codebase large enough to need a map? (if >50 files Claude might touch, yes)
- What's the read pattern? (feature-by-feature? always start with the same entry point?)

Deliver a one-paragraph "context contract" for the project:

> "For this project: load CLAUDE.md (auto). Read architecture.md at session start for new features. Read specific files by excerpt, not full dump. Never pre-load reference docs; fetch on demand. Reset context when switching major features."

---

## Deliverables

By the end of this kickoff, the user has:

1. CLAUDE.md: written and in place
2. `.claude/projects/memory/`: initialized with relevant files
3. Skills list: what to install, where
4. Hooks: at least one concrete suggestion with config
5. Context norms: a sentence or two they can actually follow

If the user is in a rush, do steps 1-2 only and note what's deferred. Partial setup beats no setup.

---

## Never do this

- Don't write CLAUDE.md without the interview. Generic CLAUDE.md is worse than none; it trains Claude to ignore it.
- Don't suggest every skill. Suggest 3-5 relevant ones. More is noise.
- Don't create memory files you can't help populate. Empty files are useless.
- Don't recommend hooks without knowing if tests/linters are fast.
