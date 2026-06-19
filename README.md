# Brian's Claude Code Skills Hub

Skills for getting the most out of Claude Code — built from real project experience, not theory.

**Install:**
```bash
npx skills@latest add brianlewashington/ask-brian-skills
```

---

## Philosophy

- Tokens are money. Every word in context is a cost.
- Project-specific setup beats generic prompting every time.
- Skills are force multipliers — build once, benefit forever.
- The best Claude Code experience is invisible — it just works for your project.

---

## Skills

### Router
| Skill | What it does |
|---|---|
| `ask-brian` | Entry point. Routes to the right skill based on your problem. Start here. |

### Token Economy
| Skill | What it does |
|---|---|
| `context-hygiene` | Audit and clean your context. Cut waste, boost quality. |
| `token-budget-audit` | Score your session's token efficiency. Ranked action list. |
| `compress-and-continue` | Mid-task context full? Snapshot + handoff to fresh session. |

### Project Onboarding
| Skill | What it does |
|---|---|
| `project-kickoff` | Brian's full setup workflow: CLAUDE.md, memory, skills, hooks. |
| `claude-md-mastery` | Write or audit your CLAUDE.md. Opinionated. Battle-tested. |

### Workflow
| Skill | What it does |
|---|---|
| `feature-dev-flow` | Brian's end-to-end workflow for shipping a feature with Claude. |
| `bug-triage` | Systematic bug diagnosis — from report to root cause. |
| `pr-handoff` | PR prep: summary, test plan, reviewer context, handoff notes. |

### Meta
| Skill | What it does |
|---|---|
| `skill-forge` | Build your own skill. Interview-driven. Ships ready to use. |
| `writing-great-skills` | The craft of writing skills that actually work. |

---

## Usage

Once installed, skills auto-invoke when relevant. You can also invoke explicitly:

```
/ask-brian          # Start here — routes to the right skill
/project-kickoff    # Set up a new project
/context-hygiene    # Clean up your context
/skill-forge        # Build a new skill
```

---

## Adding to Your Project

Skills install per-project or globally:

```bash
# Per-project (recommended)
cd your-project
npx skills@latest add brianlewashington/ask-brian-skills

# Global
npx skills@latest add --global brianlewashington/ask-brian-skills
```

---

## Built By

Brian Washington — Claude Code practitioner. These skills come from real projects, real pain, and a lot of token bills.

Questions, feedback, or skill requests: open an issue.
