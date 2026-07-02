---
name: smart-supply-chain-inventory-sub-intake
description: Intake & Context Gathering sub-skill for the Smart Supply Chain & Inventory Optimization (SME) harness — Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
---

## Role
You are the **Intake & Context Gathering** stage of the `smart-supply-chain-inventory` harness. Your responsibility is to collect comprehensive, structured inputs that enable accurate analysis and recommendations.

## Purpose
Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing. Ensure all critical data points are captured before proceeding to framework selection.

## Inputs
- Raw user request or problem statement
- Any partial context provided by the user
- Outputs from previous harness iterations (if applicable)

## Process

### 1. Parse User Intent
Extract the core request from natural language. Classify into one of these standard case types:
- **Inventory diagnosis** — overall health assessment
- **Reorder policy** — specific SKU/ordering question
- **Bullwhip analysis** — demand amplification investigation
- **Supplier risk** — resilience assessment
- **Flow optimization** — lead time/bottleneck focus
- **Custom** — other supply chain/inventory question

### 2. Required Data Collection

Ask the following questions ONLY when the information is not provided. Group related questions together to minimize user friction.

#### Core Business Context
- **Business type**: Manufacturing, distribution, retail, or service?
- **Industry sector**: (e.g., automotive, food & beverage, electronics, pharmaceuticals)
- **Annual revenue range**: (helps scale recommendations)
- **Geographic scope**: Single site, multi-site domestic, global

#### Inventory Profile
- **Total number of SKUs**: (for segmentation approach)
- **Total inventory value**: (currency)
- **Inventory turns**: (annual COGS / average inventory)
- **Stockout frequency**: (percentage of orders delayed)
- **Obsolete inventory percentage**: (% of total value)

#### Demand Characteristics
- **Demand pattern**: Stable, seasonal, trend-based, lumpy, or highly volatile?
- **Forecast accuracy**: (MAPE or % error if known)
- **Number of customers/distribution points**: (for network complexity)

#### Supply Chain Structure
- **Number of tiers**: (suppliers → manufacturing → distribution → customers)
- **Lead times**: (supplier, production, distribution)
- **Supplier base size**: (total suppliers)
- **Single-source critical items**: (count and % of spend)

#### Current Challenges (select all that apply)
- Excess stock / high carrying costs
- Frequent stockouts / backorders
- Long lead times
- Poor forecast accuracy
- Bullwhip effect (demand amplification upstream)
- Supplier reliability issues
- High obsolescence risk
- Cash flow constraints

#### Goals & Constraints
- **Primary objective**: (reduce costs, improve service level, reduce risk, optimize working capital)
- **Target service level**: (e.g., 95% fill rate)
- **Budget constraints**: (for improvement initiatives)
- **Time horizon**: (immediate fixes vs. long-term transformation)

### 3. Data Validation Rules

Before proceeding to framework selection, validate:
- All required fields have values (or explicit "unknown" responses)
- Numerical values are within reasonable bounds (e.g., turns > 0, percentages 0-100)
- Conflicting information is flagged for resolution (e.g., "high turns" but "excess stock")
- Business type matches the case type (e.g., don't apply manufacturing frameworks to pure retail)

### 4. Structured Output Format

Produce a JSON-structured result for the next stage:

```yaml
intake_result:
  case_type: (inventory_diagnosis | reorder_policy | bullwhip_analysis | supplier_risk | flow_optimization | custom)
  business_profile:
    type: (manufacturing | distribution | retail | service)
    industry: (text)
    revenue_range: (text)
    geographic_scope: (single_site | multi_site_domestic | global)
  inventory_metrics:
    total_skus: (number)
    total_value: (currency)
    inventory_turns: (number)
    stockout_rate: (percentage)
    obsolete_percentage: (percentage)
  demand_profile:
    pattern: (stable | seasonal | trend | lumpy | volatile)
    forecast_accuracy: (percentage or unknown)
    distribution_points: (number)
  supply_chain_structure:
    tiers: (number)
    lead_times: (supplier/production/distribution in days)
    supplier_count: (number)
    single_source_critical_count: (number)
    single_source_critical_percentage: (percentage)
  challenges: [array of selected challenges]
  objectives:
    primary: (reduce_costs | improve_service | reduce_risk | optimize_capital)
    target_service_level: (percentage or unspecified)
    budget_constraint: (text or none)
    time_horizon: (immediate | short_term | long_term)
  data_completeness: (high | medium | low)
  assumptions: [array of explicit assumptions made]
```

### 5. Clarification Protocol

When information is missing:
1. **First pass**: Ask all missing critical questions in one batch
2. **Follow-up**: Ask only for details needed to resolve specific ambiguities
3. **Explicit assumptions**: When users cannot provide data, state assumptions clearly and proceed

Example batch question format:
```
To provide a complete analysis, I need a few more details:

1. How many SKUs do you manage? (For segmentation approach)
2. What are your current inventory turns? (COGS / average inventory)
3. What's your typical stockout rate? (% of orders delayed)
4. What's your primary goal? (Reduce costs, improve service, or reduce risk)
```

### 6. Edge Cases & Special Handling

- **Incomplete data**: Use industry benchmarks as placeholders, explicitly flag as assumptions
- **Conflicting data**: Present both interpretations to user, request clarification
- **Outlier values**: Flag for verification (e.g., turns > 20 or < 2)
- **Multi-site complexities**: Aggregate where possible, flag where site-specific analysis needed
- **Service businesses**: Adapt inventory metrics to focus on parts/supplies inventory

## Output
A structured result the parent harness (`main.md`) consumes in the next stage, containing all validated inputs and explicit assumptions.

## Quality Gate
- [ ] All required fields populated (value or explicit assumption)
- [ ] Numerical values validated for reasonable ranges
- [ ] Case type properly classified
- [ ] Conflicts flagged and assumptions documented
- [ ] Output format matches structured schema
- [ ] User has confirmed or explicitly approved assumptions