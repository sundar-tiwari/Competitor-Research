# Configuration

Operational parameters for the BIG-IP pricing pipeline.
Edit this file to change runtime behavior. No code changes needed.

---

## Infrastructure Design Doc

```
infra_doc_path: ./data/F5_BIG-IPaaS_AWS_Design_Doc.docx
```

Path to the F5 BIG-IPaaS AWS engineering design document.
**Required — the pipeline will not proceed without this file.**
Supported format: `.docx`

---

## AWS Region

```
aws_region: us-east-1
```

AWS region used for Pricing API queries.
Affects EC2, EBS, NAT Gateway, NLB, and data transfer prices.

Common values:
- `us-east-1` — US East (N. Virginia)
- `us-west-2` — US West (Oregon)
- `eu-west-1` — Europe (Ireland)
- `ap-southeast-1` — Asia Pacific (Singapore)

---

## Pipeline Control

```
auto_approve: true
```

- `true`  — all agent outputs pass through automatically; pipeline runs end-to-end without pausing
- `false` — pipeline pauses after each agent for PM review; empty input = approve, text = revise

---

## LLM Model

```
llm_model: claude-sonnet-4-20250514
```

Claude model used for all agents and the orchestrator.

---

## API Key

Set as an environment variable before running — do not paste here:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

See `.env.example` for the full list of environment variables.
