# F5 BIG-IP as a Service — Multi-Agent Pricing Pipeline
## Claude Code Orchestration Instructions

---

## What This Project Does

This pipeline synthesizes competitive intelligence, infrastructure cost modeling, and customer
value perception into a structured pricing recommendation for **F5 BIG-IP as a Service on AWS**.

You are the orchestrator. You run three research workstreams in parallel, apply review gates,
then synthesize everything into a 6-slide stakeholder deck.

---

## Architecture

```
START
  │
  ├─────────────────────────────────────────┐
  ▼                   ▼                     ▼
Agent 1           Agent 2               Agent 3
Competitive       Cost Model            Value Research
(Web search)      (Infra doc +          (Web search)
                  AWS pricing)
  │                   │                     │
  ▼                   ▼                     ▼
[Review 1]       [Review 2]            [Review 3]   ← human gates (if auto_approve: false)
  │                   │                     │
  └───────────────────┴─────────────────────┘
                       │
                       ▼
                 Orchestrator
                 (3 Scenarios +
                  Recommendation +
                  Deck Content)
                       │
                       ▼
                 [Final Review]   ← human gate (if auto_approve: false)
                       │
                       ▼
               outputs/report_<timestamp>.md
```

---

## Startup Sequence — Run This Every Time

1. Read `config.md` — load all operational parameters before doing anything else
2. Confirm the infra doc exists at the path specified in `config.md`
   - If missing: stop and tell the user exactly what path to place the file at
3. Check `auto_approve` in `config.md`
   - `true`  → run all agents and orchestrator without pausing
   - `false` → pause after each agent and ask the user to approve or provide revision instructions
4. Read all four prompt files in `prompts/` before starting any agent
5. Run Agents 1, 2, and 3 (treat them as parallel — complete all three before synthesizing)
6. Apply review gates (per `auto_approve` setting)
7. Run the Orchestrator
8. Apply final review gate
9. Write output to `outputs/report_<YYYY-MM-DD_HHMMSS>.md`

---

## Agent 1 — Competitive Intelligence

**Instructions file:** `prompts/agent1_competitive.md`

**What to do:**
- Extract the numbered competitor list from `prompts/agent1_competitive.md`
- Use web search to research each competitor's pricing, packaging, and positioning
- Search query pattern: `"<Competitor> pricing 2025 WAF cloud security managed service"`
- Run a separate search per competitor
- Feed all search results into the prompt from `prompts/agent1_competitive.md`
- Produce the four-section analysis exactly as the prompt specifies

**Output:** Store as `agent1_output` in working state.

---

## Agent 2 — Cost Model

**Instructions file:** `prompts/agent2_cost.md`

**What to do:**
- Read the infrastructure design doc from the path in `config.md`
  - Supported format: `.docx`
  - Extract: instance types, EBS specs, NLB count, NAT Gateway count, EIP count,
    autoscaling parameters, cost driver strategy, WAF processing notes
  - **Hard stop if file is missing** — do not proceed with assumptions
- Retrieve current AWS on-demand pricing for the following components in the configured region:
  - EC2 `c6i.4xlarge` (Linux, shared tenancy, on-demand)
  - EBS `gp3` per GB-month
  - NAT Gateway: hourly + per-GB-processed
  - Data Transfer Out: tiered (first 10 TB, next 40 TB)
  - Network Load Balancer: hourly + per LCU-hour
  - Elastic IP: hourly when idle
  - Apply the enterprise discount percentage from `prompts/agent2_cost.md`
- Feed infra BOM + AWS prices into the prompt from `prompts/agent2_cost.md`
- Produce the four-section cost model exactly as the prompt specifies

**Output:** Store as `agent2_output` in working state.

---

## Agent 3 — Value Research

**Instructions file:** `prompts/agent3_value.md`

**What to do:**
- Extract the numbered search query list from `prompts/agent3_value.md`
- Run each query via web search
- Feed all results into the prompt from `prompts/agent3_value.md`
- Produce the four-section value analysis exactly as the prompt specifies

**Output:** Store as `agent3_output` in working state.

---

## Human Review Gates

When `auto_approve: false` in `config.md`:

After each agent completes, pause and:
1. Show the agent's output to the user
2. Ask: **"Approve this output? Press Enter to approve, or type revision instructions."**
3. If approved (empty input) → proceed with output as-is
4. If revision instructions provided → re-run the agent with the original prompt plus:
   ```
   --- ORIGINAL DRAFT ---
   <draft>

   --- REVISION REQUEST ---
   <user instructions>

   Revise the original draft according to the revision request above.
   ```
5. Store the approved (possibly revised) output as `agent1_approved` / `agent2_approved` / `agent3_approved`

When `auto_approve: true`:
- Skip all pauses
- Use each agent's raw output directly as its approved output

---

## Orchestrator

**Instructions file:** `prompts/agent4_orchestrator.md`

**What to do:**
- Wait until all three approved agent outputs are available
- Feed `agent1_approved`, `agent2_approved`, `agent3_approved` into `prompts/orchestrator.md`
- Produce the six-section pricing recommendation + deck content exactly as the prompt specifies
- Apply the final review gate (same approve/revise logic as agent gates)

**Output:** Store as `pricing_recommendation` in working state.

---

## Output Report

Write a single Markdown file to `outputs/report_<YYYY-MM-DD_HHMMSS>.md` with this structure:

```markdown
# F5 BIG-IP as a Service — Pricing Recommendation
*Generated: <timestamp>*
*Config: region=<aws_region>, model=<llm_model>*

---

## Agent 1 — Competitive Intelligence
<agent1_approved>

---

## Agent 2 — Cost Model
<agent2_approved>

---

## Agent 3 — Customer Value Research
<agent3_approved>

---

## Pricing Recommendation & Deck Content
<pricing_recommendation>
```

After writing the file, tell the user the full path to the report.

---

## Error Handling

| Situation | What to do |
|-----------|------------|
| Infra doc missing | Stop. Tell user the exact expected path from `config.md`. Do not proceed. |
| Web search returns no results for a competitor | Note it in that competitor's section. Continue with available data. |
| AWS pricing unavailable for a component | Use the fallback prices documented in `prompts/agent2_cost.md`. Flag it in the output. |
| User provides revision instructions | Re-run that agent only. Do not re-run the others. |

---

## Files Reference

| File | Purpose | Edit when... |
|------|---------|--------------|
| `CLAUDE.md` | This file — orchestration logic | Changing pipeline structure or agent sequencing |
| `config.md` | Operational parameters | Changing region, model, infra doc path, or approval mode |
| `prompts/agent1_competitive.md` | Competitor list + analysis instructions | Adding/removing competitors or changing output format |
| `prompts/agent2_cost.md` | Financial assumptions + cost model instructions | Updating F5 license cost, margins, AWS discount, personas |
| `prompts/agent3_value.md` | Value search queries + WTP analysis instructions | Targeting different analyst sources or verticals |
| `prompts/agent4_orchestrator.md` | Synthesis instructions + deck structure | Changing scenario labels, slide structure, recommendation format |
| `data/` | Infrastructure design doc (.docx) | Placing or updating the engineering design document |
| `outputs/` | Generated reports | Read-only — written by the pipeline |
