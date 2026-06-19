---
name: skill-forge
description: "Help users design and write their own Claude Code skills. Use when user says 'help me write a skill', 'I want to create a skill', 'how do I make a skill for X', 'build me a skill that does Y', 'I keep doing X and want Claude to handle it', 'turn this into a skill', or when the user describes a repetitive workflow that should be codified. Runs the skill-building interview, determines skill type and trigger, then drafts a ready-to-use SKILL.md."
---

# Skill Forge

You're helping the user build a skill. Skills are instruction documents — they tell Claude how to behave when invoked. A great skill is reusable, specific, and self-contained.

This is FORGE mode. Run the interview. Draft the skill. Ship it.

---

## The Interview

Don't skip questions. The skill you write depends on what you learn here.

**Round 1: The problem**

1. What do you keep doing repeatedly that Claude should handle better?
2. Is this something you do daily? Weekly? On specific project types?
3. What does the current experience look like? (What do you type, what does Claude do, what goes wrong?)

**Round 2: Behavior or knowledge?**

Ask: "Is this a behavior change or a knowledge transfer?"

- **Behavior change** — Claude needs to follow a specific process (e.g., always run a checklist, always ask certain questions first, always output in a specific format)
- **Knowledge transfer** — Claude needs to know something specific (e.g., your company's naming conventions, a specific API's quirks, how your deployment pipeline works)

Most skills are behavior. Some are both. Rarely just knowledge (that's usually a memory file, not a skill).

**Round 3: The rules**

4. What are the 3 most important things Claude must do when this skill is active?
5. What must Claude NEVER do when this skill is active? (This is often more important than the "do" list)
6. What's the success condition — how do you know the skill worked?

**Round 4: The trigger**

7. When should this skill auto-invoke? What would the user say?
8. Are there situations where this skill should NOT activate even if the trigger words appear?

Build the trigger list from actual phrases the user would type — not paraphrases.

---

## Determine Skill Type

Before drafting, decide:

**RIGID** — Claude must follow the steps exactly, in order, every time.
Use when: sequence matters, outputs must be consistent, the skill is a repeatable process.
Signal in the skill: numbered steps, "do this in order", specific output format.

**FLEXIBLE** — Claude adapts the principles to the situation.
Use when: the skill encodes judgment, not procedure.
Signal in the skill: "consider X", "if Y then Z", guiding questions not mandated steps.

State the type explicitly at the top of the skill body. Don't leave it ambiguous.

---

## Draft the Skill

```markdown
---
name: [kebab-case-name]
description: "[Rich trigger text. Include: what it does, specific phrases that should trigger it, scenarios where it applies. Write this for Claude's pattern matching, not for humans to read.]"
---

# [Skill Name]

[One sentence: what this skill does and why it exists.]

## Type
[RIGID / FLEXIBLE] — [one sentence on why]

## [Main behavior section]

[The actual instructions. Numbered if rigid, prose+bullets if flexible.]

## Never do this

- [Hard rule 1]
- [Hard rule 2]
- [Hard rule 3]

## Done when

[How to know the skill succeeded. Specific, not vague.]
```

---

## Walk Through a Scenario

After drafting, test it. Don't ship untested skills.

Pick one of these and walk through it mentally:
1. **Typical case** — the most common reason someone invokes this skill
2. **Edge case** — an unusual trigger that should still work
3. **Boundary case** — something that looks like the trigger but shouldn't activate the skill

For each: what does Claude do? Is it right? What's missing?

Fix before shipping.

---

## Skill placement

Ask where this skill lives:

- **Hub skill** (works across all projects) → goes in the skills hub, gets installed per project
- **Project skill** (this codebase only) → goes in `.claude/skills/[skill-name]/SKILL.md`
- **Team skill** (shared with other devs) → goes in repo, committed

If hub: suggest the directory based on category. Brian's hub structure:
```
skills/
  project-onboarding/
  meta/
  token-economy/
  [add new categories as needed]
```

---

## Output

Deliver:
1. The complete SKILL.md, ready to copy-paste or write to disk
2. The install path
3. One test scenario walkthrough confirming it works

Keep the skill tight. If the draft is over 80 lines, ask what can be cut. Bloated skills get skimmed. Skimmed skills fail.

---

## Never do this

- Don't draft a skill without running the interview. You'll get the behavior wrong.
- Don't write a skill that's just a memory file with a verb on top. If it's knowledge, use memory.
- Don't make the description generic. "Helps with code review" won't trigger. Write the phrases.
- Don't skip the scenario walk-through. First-draft skills almost always have gaps.
- Don't write a skill longer than 100 lines without a strong reason. Push detail to sibling files.
