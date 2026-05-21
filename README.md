# F5 BIG-IP as a Service — Pricing Pipeline

A Claude Code multi-agent pipeline that synthesizes competitive intelligence,
infrastructure cost modeling, and customer value research into a structured
pricing recommendation for F5 BIG-IP as a Service on AWS.

---

## Quickstart

```bash
# 1. Set your API key
export ANTHROPIC_API_KEY=sk-ant-...

# 2. Place your infrastructure design doc
cp /path/to/F5_BIG-IPaaS_AWS_Design_Doc.docx ./data/

# 3. Run the pipeline
claude
```

Claude Code reads `CLAUDE.md` automatically and runs the full pipeline.

---

## How It Works

Three research agents run in parallel, then an orchestrator synthesizes their outputs:

| Agent | Role | Data Source |
|-------|------|-------------|
| Agent 1 — Competition | Competitor pricing landscape | Web search |
| Agent 2 — Cost | F5 COGS per persona + price floor | Infra design doc + AWS Pricing |
| Agent 3 — Value | Customer WTP + value benchmarks | Web search |
| Orchestrator | 3 pricing scenarios + deck content | All three agent outputs |

---

## Configuration

All tunable parameters live in Markdown files — no code to edit.

| To change... | Edit this file |
|---|---|
| AWS region, approval mode, model | `config.md` |
| Competitor list | `prompts/agent1_competitive.md` |
| F5 license cost, margins, AWS discount | `prompts/agent2_cost.md` |
| Value research queries | `prompts/agent3_value.md` |
| Deck structure, scenario labels | `prompts/agent4_orchestrator.md` |

---

## Output

Each run writes a timestamped report to `outputs/report_YYYY-MM-DD_HHMMSS.md`
containing all four agent outputs and the final pricing recommendation.

---

## File Structure

```
bigip-pricing-agents/
├── CLAUDE.md                        ← pipeline orchestration (Claude Code reads this)
├── config.md                        ← operational parameters
├── README.md                        ← this file
├── prompts/
│   ├── agent1_competitive.md        ← competitor list + analysis instructions
│   ├── agent2_cost.md               ← financial assumptions + cost model instructions
│   ├── agent3_value.md              ← value research queries + WTP instructions
│   └── agent4_orchestrator.md       ← synthesis + deck content instructions
├── data/
│   └── F5_BIG-IPaaS_AWS_Design_Doc.docx   ← place your design doc here
└── outputs/
    └── report_<timestamp>.md        ← generated reports (git-ignored)
```

---

## Human Review Mode

Set `auto_approve: false` in `config.md` to pause after each agent for PM review.

When paused, Claude will show you the agent's draft and ask:
- **Press Enter** to approve and continue
- **Type revision instructions** to have the agent revise before proceeding

---

## Environment Variables

See `.env.example` for required variables.

```bash
ANTHROPIC_API_KEY=sk-ant-...   # required
```
