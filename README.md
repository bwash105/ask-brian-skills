# ask-brian-skills

11 Claude Code skills for cutting token waste, onboarding a project to Claude Code, running feature and bug workflows, preparing PRs, and writing new skills. I use them daily in my own projects.

**Install:**
```bash
npx skills@latest add bwash105/ask-brian-skills
```

---

## Philosophy

- Tokens are money. Every word in context is a cost.
- Project-specific setup beats generic prompting every time.
- A skill written once replaces the same instructions typed into every session.
- Good setup is invisible: Claude follows the project's rules without being reminded.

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
| `project-kickoff` | Full project setup: CLAUDE.md, memory, skills, hooks. |
| `claude-md-mastery` | Write or audit a CLAUDE.md against a fixed checklist of anti-patterns. |

### Workflow
| Skill | What it does |
|---|---|
| `feature-dev-flow` | End-to-end workflow for shipping a feature: brief, plan, build, verify. |
| `bug-triage` | Systematic bug diagnosis: from report to root cause. |
| `pr-handoff` | PR prep: summary, test plan, reviewer context, handoff notes. |

### Meta
| Skill | What it does |
|---|---|
| `skill-forge` | Build your own skill. Interview-driven. Ships ready to use. |
| `writing-great-skills` | Reference for writing skill triggers and instructions that Claude follows. |

---

## Usage

Once installed, skills auto-invoke when relevant. You can also invoke explicitly:

```
/ask-brian          # Start here: routes to the right skill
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
npx skills@latest add bwash105/ask-brian-skills

# Global
npx skills@latest add --global bwash105/ask-brian-skills
```

---

## Author

Brian Washington ([github.com/bwash105](https://github.com/bwash105)). MIT licensed.

Questions, feedback, or skill requests: open an issue.
