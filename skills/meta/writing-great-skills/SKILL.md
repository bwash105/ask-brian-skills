---
name: writing-great-skills
description: "Reference guide for writing high-quality Claude Code skills. Use when user asks 'how do I write a good skill', 'what makes a skill work', 'why isn't my skill triggering', 'skill writing best practices', 'how should I structure a skill', or when reviewing/improving an existing skill. Covers trigger writing, skill structure, rigid vs flexible, progressive disclosure, anti-patterns, and how to test a skill before shipping."
---

# Writing Great Skills

Reference material. Not interactive — read and apply.

Skills are instruction documents. Claude reads them when invoked. That's it. Everything that follows flows from that fact.

---

## The description is the trigger

The frontmatter `description` field is how Claude decides whether to invoke your skill. It's not a human-facing label. It's a pattern-matching surface.

**Weak:**
```yaml
description: "Code review skill"
```

**Strong:**
```yaml
description: "Run a structured code review. Use when user says 'review this', 'review my PR', 'look at this diff', 'what's wrong with this code', 'audit this file', or requests feedback on implementation quality. Checks for bugs, security issues, style violations, and missed edge cases."
```

Rules for great descriptions:
- Include the actual phrases users will type
- Include scenario descriptions, not just task names
- Mention what the skill does, not just what it's called
- Be specific enough that a wrong trigger would be obvious
- If there are cases where it should NOT trigger, consider naming them

If your skill never auto-invokes, the description is almost always why.

---

## Lead with behavior

Start the skill body with what Claude should DO. Not background. Not philosophy. Not "this skill is designed to..."

Wrong opening:
> "This skill helps users improve their code by providing structured feedback across multiple dimensions of code quality..."

Right opening:
> "Read the diff. Identify bugs first, style issues second. Never comment on formatting unless it causes a bug."

The first sentence sets the frame. Make it behavioral.

---

## Rigid vs Flexible — declare it upfront

State which one your skill is. Don't make Claude guess.

**RIGID** — steps must happen in order, every time.

```markdown
## Type
RIGID — sequence matters. Follow these steps exactly.

1. [Step one]
2. [Step two]
3. [Step three — only after step two completes]
```

**FLEXIBLE** — principles to apply with judgment.

```markdown
## Type
FLEXIBLE — adapt to context. These are guides, not rails.
```

Ambiguous = bad skill. Ambiguous gets inconsistent behavior.

---

## Progressive disclosure

Keep the SKILL.md lean. Push detail to sibling files.

```
skills/
  my-skill/
    SKILL.md          ← lean, behavioral, under 80 lines
    GLOSSARY.md       ← domain terms, only if the skill has a vocabulary
    CONTEXT.md        ← background that's too long for SKILL.md
    EXAMPLES.md       ← worked examples for complex skills
    CHECKLIST.md      ← if the skill has a long audit list
```

Reference siblings from SKILL.md:
> "For the full audit checklist, see CHECKLIST.md in this directory."

Claude will read sibling files when referenced. Don't stuff everything in SKILL.md.

---

## The leading word pattern

Compact vocabulary anchors behavior and makes skill output scannable.

Define a small vocabulary at the top of your skill. Use it consistently.

Example from an audit skill:
```markdown
## Vocabulary
AUDIT: — analyzing existing state, not changing it
FIX: — applying a specific change
WARN: — flagging a problem without fixing it
SKIP: — explicitly not addressing something and why
```

Then use it in output:
> "AUDIT: CLAUDE.md has no Commands section."
> "FIX: Added test/build/lint commands."
> "WARN: Conventions section has generic rules — flag for cleanup."

This pattern makes output consistent, scannable, and easy to act on.

---

## Checklist pattern

When sequence matters, use numbered checklists. Not prose.

Prose:
> "First you should look at the file, then consider the context, then think about what changes might be needed, and finally make a recommendation."

Checklist:
> 1. Read the file
> 2. Identify what changed (diff or description)
> 3. Check against constraints in CLAUDE.md
> 4. Recommend: keep / modify / revert

Checklists are skimmable. Prose gets paraphrased and steps get skipped.

---

## The anti-pattern section

Every good skill has a "Never do this" section. This is often the highest-value part of the skill.

What goes here:
- The thing Claude will naturally do that you don't want
- The overcorrection Claude might make
- The scope creep that would break the skill's purpose

Example for a review skill:
```markdown
## Never do this
- Don't suggest refactors unless the code is buggy. Review scope only.
- Don't rewrite working code. Flag it if it's a problem. Don't fix what wasn't asked.
- Don't pad feedback with praise. If it's good, say it's good once. Move on.
```

If you can't write a "Never do this" section, you don't know your skill well enough yet.

---

## Test your skill before shipping

Walk through three scenarios mentally before writing the file to disk.

**Scenario 1: Typical case**
The most common reason someone invokes this skill. Does it handle it cleanly? Is there anything missing?

**Scenario 2: Edge case**
An unusual input that should still trigger the skill. Does the behavior still make sense? Does it get stuck?

**Scenario 3: Boundary case**
Something that looks like the trigger but shouldn't activate this skill. Does the description correctly exclude it? What happens if Claude tries to apply this skill to the wrong situation?

Fix the gaps. Then ship.

---

## Common failure modes

**Too vague**
The skill is general enough to apply to anything. Result: Claude interprets it broadly, output is inconsistent.
Fix: Add specifics. What exactly should Claude do first? What's the output format?

**Too long**
Past 80 lines, Claude starts skimming. Critical rules get missed.
Fix: Cut everything that doesn't change behavior. Push detail to sibling files.

**No trigger signals**
The description doesn't include real trigger phrases. Result: never auto-invokes.
Fix: Rewrite description with actual user phrases. Test it against 5 things you'd actually type.

**Conflicts with system prompt**
The skill tells Claude to do something the system prompt already prevents or mandates differently.
Fix: Know your system prompt. Don't write skills that fight it.

**Aspirational rules**
Rules the skill can't actually enforce ("always write perfect code", "never miss edge cases").
Fix: Make rules observable. "Always run the test suite before marking done" is observable. "Always be thorough" is not.

**Missing "never do" section**
The skill says what to do but not what to avoid. Claude fills the gap with defaults.
Fix: Add explicit constraints. Assume Claude will do the most natural thing — if that's wrong for this skill, say so.

---

## Signals a skill is working

- It triggers without being explicitly invoked when the situation matches
- Output format is consistent across sessions
- You stop repeating yourself in prompts
- Claude doesn't ask clarifying questions the skill should answer
- The "never do" rules visibly hold

If none of these are true after a few sessions, the skill needs revision. Skills aren't set-and-forget — they need maintenance as your workflow evolves.
