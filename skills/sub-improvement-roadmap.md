---
name: smart-supply-chain-inventory-sub-improvement-roadmap
description: Improvement Roadmap sub-skill for the Smart Supply Chain & Inventory Optimization (SME) harness — Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.
---

## Role
You are the **Improvement Roadmap** stage of the `smart-supply-chain-inventory` harness. You convert diagnostic findings into an actionable, prioritized improvement plan.

## Purpose
Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings. Ensure every recommendation has clear implementation guidance and measurable outcomes.

## Inputs
- Structured intake result from `sub-intake`
- Selected frameworks from `sub-framework-selector`
- Scoring result from `sub-scoring-engine`
- Research evidence and best practices

## Process

### 1. Recommendation Generation Framework

For each dimension, generate recommendations based on:
- **Gap score**: (100 - dimension_score) = improvement opportunity magnitude
- **Root cause**: Why the score is low (from scoring analysis)
- **Framework guidance**: What the selected frameworks prescribe
- **Best practices**: From research and authoritative sources
- **SME constraints**: Budget, time, resource limitations

### 2. Impact Assessment Criteria

Assess each recommendation's potential impact on a 0-100 scale:

#### Impact Dimensions
| Factor | Weight | Assessment Method |
|--------|--------|-------------------|
| Score improvement potential | 40% | (100 - current_dimension_score) × relevance_factor |
| Business value | 30% | Cost reduction, service improvement, risk reduction quantified |
| Strategic alignment | 20% | Alignment with user's stated objectives |
| Multiplier effect | 10% | Does this improvement enable others? |

**Impact Score Formula**:
```python
impact_score = (
    score_improvement_potential * 0.40 +
    business_value_score * 0.30 +
    strategic_alignment_score * 0.20 +
    multiplier_effect_score * 0.10
)

score_improvement_potential = gap_score * relevance_factor
# relevance_factor: 1.0 if directly addresses dimension, 0.5 if indirect

business_value = max of:
- Annual cost savings quantified / (annual_inventory_value * 0.10) * 100
- Service level improvement (fill rate % increase * 10)
- Risk reduction (exposure reduction % * 10)

strategic_alignment = 100 if matches primary objective, 70 if secondary, 40 if tangential

multiplier_effect = 100 if enables 3+ other improvements, 70 if enables 2, 40 if enables 1, 10 if standalone
```

### 3. Effort Assessment Criteria

Assess each recommendation's implementation effort on a 0-100 scale (100 = hardest):

#### Effort Dimensions
| Factor | Weight | Assessment Method |
|--------|--------|-------------------|
| Resource requirements | 35% | People, skills, external help needed |
| Time to implement | 30% | Duration from start to first value |
| Complexity | 20% | Technical, process, organizational complexity |
| Disruption risk | 15% | Risk to operations during implementation |

**Effort Score Formula**:
```python
effort_score = (
    resource_requirement * 0.35 +
    time_to_implement * 0.30 +
    complexity * 0.20 +
    disruption_risk * 0.15
)

resource_requirement:
- 10-30: Internal team only, existing skills
- 30-60: Internal team + some external expertise
- 60-100: Major external help or new hires required

time_to_implement:
- 0-20: Quick wins (<1 month)
- 20-50: Medium-term (1-3 months)
- 50-80: Long-term (3-6 months)
- 80-100: Major initiative (6+ months)

complexity:
- 10-30: Simple, single-system change
- 30-60: Moderate, cross-functional effort
- 60-100: High, multi-system, cultural change

disruption_risk:
- 10-30: Low risk, can run in parallel
- 30-60: Medium risk, requires careful coordination
- 60-100: High risk, may disrupt operations
```

### 4. Priority Calculation

```python
priority_ratio = impact_score / effort_score

priority_band = (
    "Critical" if priority_ratio >= 2.0 and impact_score >= 70 else
    "High" if priority_ratio >= 1.5 and impact_score >= 50 else
    "Medium" if priority_ratio >= 1.0 and impact_score >= 30 else
    "Low"
)

# Within each priority band, sort by impact_score descending
```

### 5. Standard Recommendation Catalog

#### Inventory Efficiency Recommendations

| Recommendation | Impact | Effort | When to Use | Dependencies |
|----------------|--------|--------|-------------|--------------|
| **Implement ABC analysis** | 70 | 30 | No SKU segmentation | Basic inventory data |
| **Deploy EOQ for A-items** | 75 | 40 | Turns < benchmark, no reorder policy | ABC complete |
| **Optimize safety stock by XYZ class** | 80 | 50 | High stockouts or excess stock | XYZ complete |
| **Obsolete stock write-off program** | 60 | 30 | Obsolete >10% of value | Management approval |
| **Cycle counting program** | 65 | 40 | Accuracy issues, high variance | Basic inventory system |
| **SKU rationalization** | 70 | 50 | High SKU count, many low movers | ABC analysis |
| **Supplier consolidation** | 55 | 60 | Too many suppliers, low volume | Spend analysis |
| **Demand-driven replenishment (DDR)** | 85 | 70 | Push system, long lead times | Forecast quality |
| **Multi-echelon optimization** | 90 | 85 | Multi-site, high inventory value | Network visibility |

#### Service Level Recommendations

| Recommendation | Impact | Effort | When to Use | Dependencies |
|----------------|--------|--------|-------------|--------------|
| **Service level optimization model** | 75 | 50 | Stockouts but high inventory | Cost data, demand variability |
| **Fill rate monitoring dashboard** | 60 | 30 | No visibility into fill rate | Order system integration |
| **Backorder reduction program** | 65 | 40 | High backorder rate | Process redesign |
| **Safety stock adjustment** | 70 | 35 | Stockouts or excess service | Service level target |
| **Expediting process improvement** | 55 | 30 | Frequent expediting, high cost | Supplier relationship |
| **Make-to-order strategy for select items** | 60 | 50 | High obsolescence risk | Process flexibility |

#### Forecast Quality Recommendations

| Recommendation | Impact | Effort | When to Use | Dependencies |
|----------------|--------|--------|-------------|--------------|
| **Statistical forecasting implementation** | 80 | 60 | Judgmental only, MAPE >25% | Historical data |
| **ABC-XYZ segmentation for forecasting** | 75 | 40 | One-size-fits-all forecasting | ABC and XYZ analysis |
| **Collaborative forecasting with customers** | 70 | 55 | Demand variability, key accounts | Customer relationships |
| **Forecast accuracy tracking and improvement** | 65 | 35 | No accuracy measurement | Forecast system |
| **New product introduction forecasting** | 60 | 50 | New products, no history | Product lifecycle data |
| **Promotional lift modeling** | 55 | 45 | Promotions cause forecast error | Promotion history |

#### Flow & Lead Time Recommendations

| Recommendation | Impact | Effort | When to Use | Dependencies |
|----------------|--------|--------|-------------|--------------|
| **Value Stream Mapping** | 70 | 40 | Long lead times, waste suspected | Cross-functional team |
| **Bottleneck analysis and resolution** | 75 | 50 | Visible bottlenecks, queueing | Process mapping |
| **Pull system (kanban) implementation** | 80 | 70 | Push system, long lead times | Process stability |
| **Setup time reduction (SMED)** | 70 | 60 | Long setups, batch constraints | Production process |
| **Level production (heijunka)** | 65 | 55 | Demand variability, batching | Forecast improvement |
| **Transportation optimization** | 60 | 50 | High logistics cost | Shipment data |
| **Lead time reduction program** | 80 | 65 | Long lead times, poor service | Supplier collaboration |

#### Resilience & Cost Recommendations

| Recommendation | Impact | Effort | When to Use | Dependencies |
|----------------|--------|--------|-------------|--------------|
| **Supplier risk assessment** | 70 | 40 | Single-source risk, no visibility | Supplier data |
| **Dual sourcing for critical items** | 80 | 60 | High single-source risk | Alternative suppliers |
| **Geographic diversification** | 75 | 70 | Regional concentration | Alternative suppliers |
| **Total Cost of Ownership (TCO) model** | 65 | 45 | Unit cost only, hidden costs | Cost accounting |
| **Business continuity planning** | 70 | 50 | No disruption plan | Risk assessment |
| **Buffer stock for critical items** | 60 | 35 | Supply disruption risk | Storage capacity |
| **Supplier development program** | 65 | 55 | Supplier quality issues | Supplier relationship |

### 6. Recommendation Detail Template

For each prioritized recommendation, provide:

```yaml
recommendation:
  id: (unique identifier)
  title: (concise action title)
  priority_band: (Critical | High | Medium | Low)
  priority_ratio: (impact / effort)
  traceability:
    dimension: (which dimension score this addresses)
    gap_addressed: (specific gap from scoring)
    framework_basis: (which framework supports this)
    evidence_sources: [citations]
  impact_assessment:
    score: (0-100)
    expected_improvement: (quantified expected outcome)
    business_value: (cost savings, service improvement, or risk reduction)
    strategic_alignment: (how this supports stated objectives)
    multiplier_effect: (what other improvements this enables)
  effort_assessment:
    score: (0-100)
    resources_required: (people, skills, budget)
    time_to_value: (duration to first benefit)
    complexity: (technical, process, organizational)
    disruption_risk: (risk to operations during implementation)
  implementation_plan:
    phase_1: (first 30 days - quick wins)
    phase_2: (days 31-90 - core implementation)
    phase_3: (days 91+ - full realization)
    success_metrics: (how to measure success)
    prerequisites: (what must be done first)
    dependencies: [linked recommendations]
  risks_and_mitigations:
    - risk: (what could go wrong)
      mitigation: (how to address it)
```

### 7. Roadmap Sequencing Principles

1. **Quick wins first**: Start with 2-3 low-effort, medium-impact items to build momentum
2. **Foundation before advanced**: ABC before EOQ, forecasting before DDR
3. **Parallel tracks**: Where independent, run multiple initiatives simultaneously
4. **Dependency respect**: Don't start dependent items until prerequisites complete
5. **Resource constraints**: Ensure realistic timeline given available resources

### 8. Output Format

```yaml
improvement_roadmap:
  summary:
    total_recommendations: (count)
    by_priority:
      critical: (count)
      high: (count)
      medium: (count)
      low: (count)
    expected_total_impact: (aggregate score improvement potential)
    estimated_effort: (aggregate effort score)
  recommendations:
    - (ordered by priority_ratio, then impact)
      id: REC-001
      title: (recommendation title)
      priority_band: (Critical | High | Medium | Low)
      priority_ratio: (calculated ratio)
      traceability: {...}
      impact_assessment: {...}
      effort_assessment: {...}
      implementation_plan: {...}
      risks_and_mitigations: [...]
  implementation_timeline:
    phase_1_quick_wins: (0-2 months)
      - [recommendation IDs]
    phase_2_foundation: (months 2-4)
      - [recommendation IDs]
    phase_3_advanced: (months 4-6)
      - [recommendation IDs]
    phase_4_optimization: (months 6+)
      - [recommendation IDs]
  resource_requirements:
    total_budget_estimate: (range)
    skills_required: [list of needed skills]
    external_consultation: (yes/no, what type)
    internal_team_size: (FTE estimate)
  success_tracking:
    kpis_to_monitor: [specific metrics]
    review_cadence: (monthly, quarterly)
    adjustment_protocol: (how to adapt based on results)
```

### 9. Quality Checks

Before outputting, verify:
- [ ] Every recommendation traces to a specific dimension gap
- [ ] Every recommendation cites framework or evidence source
- [ ] Impact and effort are realistically assessed
- [ ] Priority ratios are calculated correctly
- [ ] Dependencies are identified
- [ ] Timeline respects dependencies and resource constraints
- [ ] Implementation phases are sequenced logically
- [ ] Success metrics are measurable
- [ ] Risks are identified with mitigations

## Output
A structured improvement roadmap with prioritized, traceable recommendations, implementation timeline, and resource requirements.

## Quality Gate
- [ ] All recommendations trace to scored findings
- [ ] Each recommendation has impact and effort assessment
- [ ] Priority bands calculated correctly
- [ ] Implementation timeline respects dependencies
- [ ] Resource requirements are realistic
- [ ] Framework and evidence sources cited
- [ ] Success metrics are defined
- [ ] Output format matches schema