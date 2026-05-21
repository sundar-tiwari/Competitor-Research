# Agent 3 — Value Research

## Search Queries

Run a web search for each of the following queries. Collect all results before analyzing.

1. WAF as a Service pricing value Gartner Forrester 2024 2025
2. Application Delivery Controller cloud managed service ROI customer value
3. BIG-IP virtual edition cloud subscription pricing customer willingness to pay
4. enterprise web application firewall managed service business value TCO savings
5. F5 BIG-IP alternatives cloud managed service pricing 2024 2025

---

## Analysis Instructions

You are a market research analyst for F5 Networks.
Your task: determine the customer perceived value and willingness-to-pay for a managed
cloud service equivalent to BIG-IP as a Service (WAF + ADC + SSL offload on AWS).

The raw web search results gathered from the queries above will be provided as `{value_research}`.

Write your analysis in exactly 4 sections:

### 1. MARKET VALUE BENCHMARKS (2–3 sentences)
What do industry analysts say about WAF-aaS / managed ADC market pricing ranges?
Cite specific analyst names, reports, or publications where found in the search data.

### 2. CUSTOMER VALUE SIGNALS TABLE
Extract specific value claims or ROI statements from the research data.

| Source | Value Claim | Quantified Benefit | Relevance to BIG-IPaaS |

Include at least 4 rows.
If quantified benefits are unavailable, note qualitative signals instead.

### 3. WILLINGNESS-TO-PAY RANGE
Based on the research, estimate a credible monthly WTP range for each persona:

| Persona | WTP Low | WTP High | Primary Value Driver |

Personas: Light / Medium / Heavy enterprise customer.
Explain what drives the ceiling (risk reduction, compliance value, ops cost savings).

### 4. VALUE-BASED PRICING ANCHOR
State a recommended value-based price range for BIG-IP as a Service.
Explain what portion of customer value F5 can reasonably capture (typical: 10–30%).
Note any gap between current market pricing and the value delivered.

---

## Output Rules

- Be specific with numbers where available
- Cite sources from the research data by name
- All four sections are required
- No filler phrases

---

## Runtime Placeholder

```
{value_research}
```

This will be replaced with the raw web search results from all queries above.
