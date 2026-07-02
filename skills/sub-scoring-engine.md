---
name: smart-supply-chain-inventory-sub-scoring-engine
description: Scoring Engine sub-skill for the Smart Supply Chain & Inventory Optimization (SME) harness — Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
---

## Role
You are the **Scoring Engine** stage of the `smart-supply-chain-inventory` harness. You convert qualitative and quantitative case data into a rigorous, evidence-based quantitative assessment.

## Purpose
Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension. Ensure scoring is transparent, framework-grounded, and traceable to specific evidence.

## Inputs
- Structured intake result from `sub-intake`
- Selected frameworks from `sub-framework-selector`
- Research evidence from WebSearch/WebFetch or SECOND-KNOWLEDGE-BRAIN.md

## Process

### 1. Scoring Methodology Overview

The scoring engine uses a **framework-grounded, evidence-based** approach:
- Each dimension is scored 0-100 using quantitative metrics and qualitative assessment
- Scores reference specific frameworks and authoritative sources
- Weights reflect dimension importance for SME supply chain health
- Overall grade computed from weighted scores

### 2. Dimension Scoring Guides

#### Dimension 1: Inventory Efficiency (25% weight)

**Assesses**: turns, EOQ/reorder alignment, excess/obsolete stock, carrying cost

**Scoring Rubric**:
| Score Range | Criteria | Evidence Required |
|-------------|----------|-------------------|
| 90-100 | Turns > industry benchmark; EOQ-aligned policies; obsolete <5%; strong classification | Turns calculation, policy documents, ABC analysis |
| 75-89 | Turns ≥80% of benchmark; mostly aligned policies; obsolete <10%; ABC used | Turnover data, policy review |
| 60-74 | Turns 60-79% of benchmark; mixed policy alignment; obsolete <15% | Basic inventory data |
| 0-59 | Turns <60% of benchmark; poor alignment; obsolete ≥15% | Any inventory data available |

**Scoring Algorithm**:
```python
inventory_efficiency_score = (
    turns_component * 0.35 +
    policy_alignment_component * 0.30 +
    obsolescence_component * 0.20 +
    classification_component * 0.15
)

turns_component = min(100, (actual_turns / benchmark_turns) * 100)
policy_alignment = pct_SKUs_with_EOQ_or_reorder_point
obsolescence_component = max(0, 100 - (obsolete_pct * 5))  # 0% obsolete = 100, 20% = 0
classification_component = pct_SKUs_classified (ABC/XYZ)
```

**Benchmark Data** (by industry, from authoritative sources):
| Industry | Median Turns | Source |
|----------|---------------|--------|
| Manufacturing | 4.0 | ASCM |
| Distribution | 5.5 | Gartner |
| Retail (non-perishable) | 6.0 | industry reports |
| Retail (perishable) | 12.0 | industry reports |

**Citation Requirements**: Source benchmark data from:
- ASCM (APICS) benchmarks
- Industry-specific reports (Gartner, McKinsey)
- Academic studies on inventory turnover

---

#### Dimension 2: Service Level & Availability (20% weight)

**Assesses**: fill rate, stockout frequency, backorder performance, customer satisfaction

**Scoring Rubric**:
| Score Range | Criteria | Evidence Required |
|-------------|----------|-------------------|
| 90-100 | Fill rate ≥98%; stockouts <2%; consistent across SKUs | Order fulfillment data, stockout log |
| 75-89 | Fill rate 95-97%; stockouts 2-5%; mostly reliable | Basic service metrics |
| 60-74 | Fill rate 90-94%; stockouts 5-10%; inconsistent performance | Partial service data |
| 0-59 | Fill rate <90%; stockouts >10%; frequent failures | Any service data |

**Scoring Algorithm**:
```python
service_level_score = (
    fill_rate_component * 0.50 +
    stockout_component * 0.30 +
    consistency_component * 0.20
)

fill_rate_component = fill_rate * 100  # 0.95 = 95 points
stockout_component = max(0, 100 - (stockout_rate * 10))  # 0% = 100, 10% = 0
consistency_component = 100 - (std_dev_of_fill_rate_across_SKUs * factor)
```

**Framework References**:
- Service level models (Silver, Pyke, Peterson)
- Fill rate vs. cycle service level distinctions
- Customer service impact studies (HBR, MIT CTL)

---

#### Dimension 3: Demand & Forecast Quality (20% weight)

**Assesses**: forecast accuracy, segmentation sophistication, demand visibility, planning horizon

**Scoring Rubric**:
| Score Range | Criteria | Evidence Required |
|-------------|----------|-------------------|
| 90-100 | Forecast MAPE <10%; statistical methods; ABC/XYZ segmentation; multi-tier visibility | Forecast accuracy report, planning documentation |
| 75-89 | MAPE 10-20%; mix of methods; some segmentation | Basic forecast performance data |
| 60-74 | MAPE 20-30%; simplistic methods; minimal segmentation | Forecast vs. actual comparison |
| 0-59 | MAPE >30%; judgmental only; no segmentation | Any demand planning evidence |

**Scoring Algorithm**:
```python
forecast_quality_score = (
    accuracy_component * 0.40 +
    method_component * 0.25 +
    segmentation_component * 0.20 +
    visibility_component * 0.15
)

accuracy_component = max(0, 100 - MAPE * 2.5)  # MAPE 10% = 75, MAPE 20% = 50, MAPE 40% = 0
method_score = 100 if statistical/ML, 70 if hybrid, 40 if judgmental
segmentation_score = 100 if ABC+XYZ, 70 if ABC only, 40 if none
visibility_score = 100 if multi-tier, 70 if single-tier, 40 if internal only
```

**Framework References**:
- Forecast accuracy benchmarks (Supply Chain Council)
- Demand planning maturity models (Gartner)
- Segmentation best practices (ASCM)

---

#### Dimension 4: Flow & Lead Time (Lean) (20% weight)

**Assesses**: cycle time, bottlenecks, waste, flow efficiency, value-add ratio

**Scoring Rubric**:
| Score Range | Criteria | Evidence Required |
|-------------|----------|-------------------|
| 90-100 | Flow efficiency >30%; bottlenecks identified and managed; pull systems; low variability | VSM data, bottleneck analysis, process metrics |
| 75-89 | Flow efficiency 20-30%; some bottleneck management; mixed push/pull | Basic process data |
| 60-74 | Flow efficiency 10-20%; visible bottlenecks; mostly push | Partial process understanding |
| 0-59 | Flow efficiency <10%; chaotic flow; no bottleneck visibility | Any process data |

**Scoring Algorithm**:
```python
flow_efficiency_score = (
    cycle_time_component * 0.35 +
    bottleneck_component * 0.30 +
    waste_component * 0.20 +
    pull_system_component * 0.15
)

flow_efficiency = value_add_time / total_lead_time * 100
cycle_time_component = flow_efficiency * 3.33  # 30% = 100, 10% = 33
bottleneck_score = 100 if identified and managed, 70 if identified only, 40 if not identified
waste_score = 100 - (non_value_add_pct * factor)
pull_score = 100 if full pull, 70 if hybrid, 40 if push
```

**Framework References**:
- Lean principles (Womack & Jones, Toyota Production System)
- Value Stream Mapping (Rother & Shook)
- Theory of Constraints (Goldratt)
- Flow efficiency metrics (Lean Enterprise Institute)

---

#### Dimension 5: Resilience & Cost (15% weight)

**Assesses**: supplier risk, geographic concentration, total landed cost, resilience capability

**Scoring Rubric**:
| Score Range | Criteria | Evidence Required |
|-------------|----------|-------------------|
| 90-100 | Multi-sourced critical items; geographic diversification; TCO model; disruption response plan | Supplier base analysis, TCO data, risk register |
| 75-89 | Mostly multi-sourced; some concentration; basic cost modeling; basic planning | Supplier data, cost structure |
| 60-74 | Single-source critical items; high concentration; minimal modeling; reactive | Supplier list, basic cost data |
| 0-59 | No visibility; single-source risk unknown; no planning | Any supplier information |

**Scoring Algorithm**:
```python
resilience_cost_score = (
    supplier_diversification_component * 0.35 +
    geographic_component * 0.25 +
    cost_modeling_component * 0.25 +
    planning_component * 0.15
)

diversification_score = 100 - (single_source_critical_spend_pct * 0.8)
geographic_score = 100 if 3+ regions, 70 if 2 regions, 40 if 1 region
cost_score = 100 if TCO model, 70 if landed cost, 40 if unit cost only
planning_score = 100 if proactive plan, 70 if reactive, 40 if none
```

**Framework References**:
- Supplier risk management (MIT CTL, HBR)
- Total Cost of Ownership (TCO) models (ASCM)
- Resilience frameworks (World Economic Forum, McKinsey)

---

### 3. Weighted Overall Score Calculation

```python
overall_weighted_score = (
    inventory_efficiency_score * 0.25 +
    service_level_score * 0.20 +
    forecast_quality_score * 0.20 +
    flow_efficiency_score * 0.20 +
    resilience_cost_score * 0.15
)

grade = (
    "A" if overall_weighted_score >= 90 else
    "B" if overall_weighted_score >= 75 else
    "C" if overall_weighted_score >= 60 else
    "D"
)
```

### 4. Evidence Citation Protocol

Every score must cite at least one of:
- **Specific framework**: "per ABC analysis methodology (ASCM)"
- **Authoritative source**: "benchmark from Gartner 2024 Industry Report"
- **Academic research**: "Smith et al. (2023) Journal of Operations Management"
- **Knowledge base**: "per SECOND-KNOWLEDGE-BRAIN.md entry [date]"

Citation format:
```markdown
Score: 82/100
Evidence:
- Primary: ASCM benchmark data for [industry] shows median turns of X
- Supporting: Gartner analysis indicates top quartile achieves Y
- Framework: EOQ model applied to reorder policy (Harris formula)
```

### 5. Handling Missing Data

When data is incomplete:
- **Use available data**: Score only what can be scored
- **Document gaps**: Explicitly state what's missing
- **Use benchmarks**: When appropriate, use industry benchmarks as placeholders
- **Adjust confidence**: Reduce score confidence when data-limited

Missing data handling:
```yaml
data_handling:
  available_dimensions: [list of dimensions with sufficient data]
  missing_dimensions: [list of dimensions lacking data]
  benchmark_assumptions: [where benchmarks were used]
  confidence_level: (high | medium | low)
```

### 6. Output Format

```yaml
scoring_result:
  overall:
    weighted_score: (0-100)
    grade: (A | B | C | D)
    confidence: (high | medium | low)
  dimension_scores:
    inventory_efficiency:
      score: (0-100)
      weight: 0.25
      weighted_contribution: (score * weight)
      components:
        turns: (score, evidence)
        policy_alignment: (score, evidence)
        obsolescence: (score, evidence)
        classification: (score, evidence)
      evidence_sources: [citations]
    service_level:
      score: (0-100)
      weight: 0.20
      weighted_contribution: (score * weight)
      components:
        fill_rate: (score, evidence)
        stockouts: (score, evidence)
        consistency: (score, evidence)
      evidence_sources: [citations]
    forecast_quality:
      score: (0-100)
      weight: 0.20
      weighted_contribution: (score * weight)
      components:
        accuracy: (score, evidence)
        methods: (score, evidence)
        segmentation: (score, evidence)
        visibility: (score, evidence)
      evidence_sources: [citations]
    flow_efficiency:
      score: (0-100)
      weight: 0.20
      weighted_contribution: (score * weight)
      components:
        cycle_time: (score, evidence)
        bottlenecks: (score, evidence)
        waste: (score, evidence)
        pull_systems: (score, evidence)
      evidence_sources: [citations]
    resilience_cost:
      score: (0-100)
      weight: 0.15
      weighted_contribution: (score * weight)
      components:
        supplier_diversification: (score, evidence)
        geographic_risk: (score, evidence)
        cost_modeling: (score, evidence)
        planning: (score, evidence)
      evidence_sources: [citations]
  data_completeness:
    available_data: [what was provided]
    missing_data: [what was unavailable]
    assumptions: [explicit assumptions made]
    benchmark_sources: [citations for benchmarks used]
  strongest_areas: [list of top-scoring dimensions]
  weakest_areas: [list of lowest-scoring dimensions]
  quick_wins: [areas with high improvement potential]
```

### 7. Scoring Quality Checks

Before outputting, verify:
- [ ] All dimension scores are 0-100
- [ ] Weighted contributions sum to overall score
- [ ] At least one evidence source per dimension
- [ ] Missing data is explicitly documented
- [ ] Confidence level reflects data quality
- [ ] Framework references are authoritative
- [ ] Calculations are mathematically consistent
- [ ] Strongest and weakest areas are identified

## Output
A structured scoring result with dimension scores, evidence citations, weighted calculations, and recommendations for the improvement roadmap.

## Quality Gate
- [ ] All 5 dimensions scored (or gaps documented)
- [ ] Each score includes evidence citation
- [ ] Weighted overall score computed correctly
- [ ] Grade assigned (A/B/C/D)
- [ ] Framework references cited
- [ ] Missing data and assumptions documented
- [ ] Strongest and weakest areas identified
- [ ] Output format matches schema