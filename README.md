# Executive Tooling — PM Operating System

AI-powered PM toolkit for the **Salesforce Executive Tooling** team. Built on top of [PM-OS](https://github.com/Sach1ng/PM-operating-OS), personalized for our team's context, goals, and tools.

Clone this repo and get Claude or Cursor acting as your PM Chief of Staff — with full context on our product, customers, goals, and workflows already loaded.

---

## What this gives you

| | What it is | Examples |
|---|---|---|
| **Context** | Claude/Cursor knows our team, goals, tools, and customers | No need to explain what Executive Tooling is every time |
| **Skills** | On-demand PM capabilities | Write a PRD, draft an exec update, design an experiment |
| **Agents** | Specialized assistants for recurring workflows | Feedback analysis, weekly planning, strategy review |
| **Knowledge base** | Our strategy, personas, and metrics in structured files | `knowledge/executive-tooling/` |
| **Memory** | Accumulates decisions and context over time | Agents get smarter the more you use them |

---

## Getting started

### Option A — Claude Code (recommended for non-Cursor users)

1. **Clone the repo**
   ```bash
   git clone https://github.com/haveanicehouse/PM-operating-OS.git
   cd PM-operating-OS
   ```

2. **Open with Claude Code**
   ```bash
   claude .
   ```
   Claude automatically reads `CLAUDE.md` and loads full team context.

3. **Start working** — try any of these prompts:
   - `"Write a PRD for [feature]"`
   - `"Prioritize my action items"`
   - `"Draft an exec update for this week"`
   - `"Review this spec for strategic alignment"`
   - `"Plan my week"`

### Option B — Cursor IDE

1. **Clone the repo**
   ```bash
   git clone https://github.com/haveanicehouse/PM-operating-OS.git
   cd PM-operating-OS
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run setup**
   ```bash
   ./scripts/setup.sh --copy
   ```
   This deploys skills, agents, and rules to `~/.cursor/`.

4. **Open in Cursor** and restart — context and skills load automatically.

5. **Optional:** Connect MCPs (Slack, Google Drive, etc.) — see [MCP_SETUP.md](MCP_SETUP.md).

---

## This quarter's goals

Claude and Cursor are aware of these. Reference them by name in any prompt.

| # | Goal | What it is |
|---|------|------------|
| 1 | **Consumption Agent** | AI-powered consumption insights for executives |
| 2 | **Product Funnel Tool** | End-to-end funnel visibility for leadership |
| 3 | **Attrition Insights** | Predictive attrition signals for exec decision-making |

---

## Our team stack

| Category | Tools |
|----------|-------|
| Communication | Slack |
| Documents | Google Drive |
| Design | Figma |
| Engineering | GitHub |
| Docs / Wiki | Confluence / Notion |
| CRM | Salesforce |

---

## Skills — what you can ask Claude/Cursor to do

### Daily use
| Prompt | What it does |
|--------|-------------|
| `"Prioritize my action items"` | Ranks tasks against our Q goals using RICE |
| `"Turn these meeting notes into action items"` | Structured action items from raw notes |
| `"Plan my week"` | Weekly plan grounded in goals and context |
| `"Write this more clearly"` | Rewrites any PM artifact for clarity |

### Building
| Prompt | What it does |
|--------|-------------|
| `"Write a PRD for [feature]"` | Full PRD with problem, solution, metrics, risks |
| `"Write a one-pager for [feature]"` | Lighter than a PRD, for quick alignment |
| `"Work backwards from [customer outcome]"` | PR/FAQ and working-backwards doc |
| `"Design an experiment for [hypothesis]"` | Experiment design with success criteria |

### Communicating
| Prompt | What it does |
|--------|-------------|
| `"Draft an exec update"` | BLUF-format leadership status update |
| `"Write a stakeholder update"` | Concise update for cross-functional partners |
| `"Draft a launch announcement"` | Slack-native launch post |
| `"Is this launch-ready?"` | Launch checklist and go/no-go recommendation |

### Strategy
| Prompt | What it does |
|--------|-------------|
| `"Connect this to our strategy"` | Maps work to pillars and Q goals |
| `"Review this spec for strategic alignment"` | Scorecard against our strategy |
| `"What if we [decision]?"` | Simulates impact using accumulated context |
| `"Log this decision"` | Captures decision trace with rationale |

### Learning
| Prompt | What it does |
|--------|-------------|
| `"Analyze customer feedback"` | Themes and PM report from Slack feedback channel |
| `"Write up this experiment"` | Structured experiment results and recommendation |
| `"Run a retrospective"` | Surfaces patterns across memory (needs 5+ entries) |

---

## Knowledge base

Our strategy and domain context lives in `knowledge/executive-tooling/`. Claude reads these automatically for roadmap and strategy questions.

| File | What's in it |
|------|-------------|
| `key-resources.md` | Entry point — links to all other docs |
| `strategy.md` | Strategic pillars, product bets, quarterly priorities |
| `customer-segments.md` | Exec personas, pain points, jobs-to-be-done |
| `metrics-and-targets.md` | Key metrics, definitions, and targets |
| `competitive-landscape.md` | Positioning vs. alternatives |

**Keep these updated** — the more current they are, the better Claude's output.

---

## Memory — context that compounds

As you use agents, context accumulates in `memory/`. Agents read previous outputs before starting, so they get better over time.

```
memory/
├── decisions/          # Key decisions and rationale
├── feedback/           # Feedback analysis runs over time
├── weekly-plans/       # Weekly plans (execution history)
├── strategy-reviews/   # Strategy review scorecards
└── exec-updates/       # Leadership status updates
```

**To get started:** After your next prioritization call or PRD approval, say `"log this decision"`. That kicks off the memory layer.

---

## Repo structure

```
PM-operating-OS/
├── CLAUDE.md                        # Context for Claude Code (read automatically)
├── AGENTS.md                        # Context for Cursor (read automatically)
├── config/
│   └── pm-os-config.yaml            # Team config — tools, goals, stakeholders
├── knowledge/
│   └── executive-tooling/           # Our strategy, personas, metrics, competitive landscape
├── skills/                          # PM skill definitions
├── templates/                       # Jinja2 templates for rules, agents, skills
├── scripts/
│   └── setup.sh                     # Generates and deploys personalized files
├── memory/                          # Accumulated context (builds over time)
├── docs/
│   └── agents.md                    # Agent documentation and trigger phrases
└── MCP_SETUP.md                     # How to connect Slack, Drive, GitHub, etc.
```

---

## Keeping this repo current

This repo works best when it reflects reality. A few habits:

- **After quarterly planning** — update `config/pm-os-config.yaml` goals and `knowledge/executive-tooling/strategy.md`
- **After user research** — add key quotes and findings to `knowledge/executive-tooling/customer-segments.md`
- **After a big decision** — say `"log this decision"` to save the rationale
- **After metrics change** — update `knowledge/executive-tooling/metrics-and-targets.md`

---

## Contributing

- **Add a skill** — create a folder in `skills/` with a `SKILL.md` following the existing format
- **Update knowledge** — edit files in `knowledge/executive-tooling/` and commit
- **Add team context** — update `CLAUDE.md` under "Learned Workspace Facts" with new durable facts

---

*Built on [PM-OS](https://github.com/Sach1ng/PM-operating-OS) by [@Sach1ng](https://github.com/Sach1ng) and [@hardiktiwari](https://github.com/hardiktiwari). Personalized for the Salesforce Executive Tooling team.*
