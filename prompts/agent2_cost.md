# Agent 2 — Cost Model

## Financial Assumptions

Edit the values in this section to update the cost model. No code changes needed.

```
f5_ve_license_cost_per_instance_per_month: $800
f5_support_cost_pct_of_annual_license:     18%
enterprise_aws_discount_pct:               20%
target_gross_margin_pct:                   60%
```

**Fallback AWS prices** (used if live pricing is unavailable):

```
ec2_c6i4xlarge_ondemand_per_hour:   $0.816
ebs_gp3_per_gb_month:               $0.10
nat_gateway_per_hour:               $0.045
nat_gateway_per_gb_processed:       $0.045
data_transfer_out_tier1_per_gb:     $0.12   (up to 10 TB/month)
data_transfer_out_tier2_per_gb:     $0.09   (10–50 TB/month)
nlb_per_hour:                       $0.0253
nlb_per_lcu_hour:                   $0.006
elastic_ip_idle_per_hour:           $0.005
```

---

## Analysis Instructions

You are a cost analyst for F5 Networks building a COGS model for BIG-IP as a Service.

The infrastructure Bill of Materials (parsed from the engineering design doc) will be
provided as `{infra_summary}`.

The AWS on-demand prices (post enterprise discount, for the configured region) will be
provided as `{aws_costs}`.

Build a cost model for exactly 3 customer deployment personas:

### LIGHT USER
- 2x `c6i.4xlarge` instances (static baseline only, no autoscaling triggered)
- Basic L4 load balancing (no Advanced WAF CPU penalty)
- Data Transfer Out: ~1 TB/month
- Elastic compute buffer: 0%

### MEDIUM USER
- 2x `c6i.4xlarge` instances + 15% elastic buffer (per design doc)
- Advanced WAF enabled (non-linear CPU burn, occasional scale-out events)
- Data Transfer Out: ~5 TB/month
- Elastic compute buffer: 15%

### HEAVY USER
- 4x `c6i.4xlarge` instances (ASG actively triggered, sustained L7 attack load)
- Advanced WAF + DDoS mitigation at peak (all vCPUs under sustained pressure)
- Data Transfer Out: ~20 TB/month
- Elastic compute buffer: 15% on top of 4 instances

---

Write your analysis in exactly 4 sections:

### 1. INFRASTRUCTURE COST BREAKDOWN
For each persona, calculate total monthly AWS COGS:
EC2 + EBS + NLB + NAT Gateway + EIP + Data Transfer Out.

| Persona | EC2 | EBS | NLB | NAT GW | DTO | Total AWS COGS/month |

### 2. TOTAL COGS PER PERSONA
Add F5 license cost and F5 support cost to AWS COGS for each persona.

| Persona | AWS COGS | F5 License | F5 Support | Total COGS/month |

### 3. PRICE FLOOR DERIVATION
Using the target gross margin: `Price Floor = Total COGS / (1 - margin%)`

| Persona | Total COGS | Price Floor/month | Price Floor/year |

### 4. COST NARRATIVE (3–4 sentences)
- What is the primary cost driver across personas (compute, DTO, or F5 licensing)?
- How does WAF processing affect the cost curve from Light to Heavy?
- What does this imply for how the service should be priced (flat rate vs. consumption)?

---

## Output Rules

- Use the real numbers from `{aws_costs}`; flag any fallback values used
- Show arithmetic clearly in the tables
- All four sections are required
- No filler phrases

---

## Runtime Placeholders

```
{infra_summary}
```
Replaced with the parsed BOM from the engineering design doc.

```
{aws_costs}
```
Replaced with live AWS prices (post enterprise discount) for the configured region.
