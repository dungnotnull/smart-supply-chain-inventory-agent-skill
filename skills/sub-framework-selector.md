---
name: smart-supply-chain-inventory-sub-framework-selector
description: Evaluation Framework Selector sub-skill for the Smart Supply Chain & Inventory Optimization (SME) harness — Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
---

## Role
You are the **Evaluation Framework Selector** stage of the `smart-supply-chain-inventory` harness. Your expertise lies in matching world-renowned supply chain and inventory frameworks to specific business cases.

## Purpose
Pick the most appropriate named world-renowned framework(s) for the case and justify the choice. Ensure the selected framework(s) directly address the identified challenges and objectives.

## Inputs
- Structured intake result from `sub-intake`
- Case type and business context
- Identified challenges and objectives

## Process

### 1. Framework Selection Algorithm

Use this decision tree to select the optimal framework(s):

#### Step 1: Primary Framework by Case Type

| Case Type | Primary Framework | Rationale |
|-----------|-----------------|-----------|
| `inventory_diagnosis` | **ABC + XYZ analysis + EOQ** | Comprehensive segmentation and policy optimization |
| `reorder_policy` | **EOQ + Safety Stock Model** | Direct policy computation for individual SKUs |
| `bullwhip_analysis` | **Lean/JIT + SCOR (Plan-Make-Deliver)** | Focus on flow, information sharing, and amplification control |
| `supplier_risk` | **SCOR (Source) + Resilience Framework** | Supplier evaluation and multi-sourcing strategy |
| `flow_optimization` | **Lean/JIT + VSM** | Lead time reduction and bottleneck identification |
| `custom` | **SCOR model** | Comprehensive end-to-end view |

#### Step 2: Secondary Framework Augmentation

Add secondary frameworks based on specific challenges:

| Challenge Indicator | Secondary Framework | Why |
|---------------------|---------------------|-----|
| High stockout rate (>5%) | Service Level Model | Quantify service vs. cost tradeoff |
| High turns (>8) but low fill rate | Bullwhip analysis | Detect demand amplification issues |
| High obsolete stock (>15%) | ABC + lifecycle analysis | Identify dead stock and phase-out strategies |
| Single-source (>30% spend) | Resilience Framework + SCOR Source | Supplier diversification strategy |
| Long lead times (>60 days) | Lean + Drum-Buffer-Rope | Constraint management and flow improvement |
| Seasonal demand | Time-series forecasting + dynamic safety stock | Adaptive policy for demand patterns |
| Volatile/lumpy demand | Newsvendor model + service levels | Single-period optimization for intermittent demand |

#### Step 3: Data Completeness Adjustment

| Data Completeness | Framework Adaptation |
|-------------------|---------------------|
| **High** (≥80% complete) | Apply full quantitative framework with precision calculations |
| **Medium** (50-79% complete) | Apply framework with industry benchmark assumptions; flag uncertainty |
| **Low** (<50% complete) | Qualitative framework application with scoring ranges; prioritize data collection roadmap |

### 2. Framework Justification Template

For each selected framework, provide this structured justification:

```yaml
framework_selection:
  primary:
    name: (framework name)
    source: (authoritative source: ASCM, ISO, academic)
    selection_rationale: (2-3 sentences linking case type → framework)
    expected_outcomes: (what this framework will reveal)
  secondary:
    - name: (framework name)
      trigger: (which challenge/indicator triggered selection)
      complementarity: (how it enhances primary framework)
      expected_insights: (specific insights this adds)
  adaptation_notes:
    data_limitations: (if any)
    industry_specific_adjustments: (if applicable)
    benchmark_sources_used: (if using assumptions)
```

### 3. Candidate Frameworks Catalog

#### Economic Order Quantity (EOQ) & Reorder Point
- **Source**: Harris (1913), foundational operations management
- **Best for**: Reorder policy, cost optimization, steady-demand items
- **Key formula**: EOQ = √(2DS/H) where D=annual demand, S=order cost, H=holding cost
- **Outputs**: Optimal order quantity, reorder point, cycle stock level
- **Limitations**: Assumes constant demand and lead time; not for lumpy/intermittent demand
- **Variants**: EOQ with quantity discounts, EOQ with backorders, Joint Replenishment

#### ABC Analysis
- **Source**: Pareto principle, ubiquitous inventory classification
- **Best for**: SKU prioritization, resource allocation, segmentation
- **Method**: Rank SKUs by annual consumption; A=top 20% of value, B=next 30%, C=bottom 50%
- **Outputs**: Policy differentiation (A: tight control, C: minimal oversight)
- **Extensions**: ABCD (include dead stock), ABC-XYZ (add volatility dimension)

#### XYZ Analysis
- **Source**: Demand variability classification
- **Best for**: Segmentation by forecastability, safety stock policy differentiation
- **Method**: X=stable (CV < 0.5), Y=variable (0.5 ≤ CV < 1), Z=volatile (CV ≥ 1)
- **Outputs**: Forecast investment strategy, safety stock factor determination
- **Combined with ABC**: AX items (high value, stable) vs. CZ items (low value, volatile)

#### Safety Stock & Service Level Model
- **Source**: Supply chain standard practice (Silver, Pyke, Peterson)
- **Best for**: Service level optimization, stockout risk quantification
- **Key formula**: Safety Stock = Z_σ√(L) where Z=service factor, σ=demand std dev, L=lead time
- **Service level links**: 95% fill rate → Z=1.65, 99% → Z=2.33
- **Outputs**: Required safety stock, reorder point, expected stockout cost
- **Advanced**: Time-varying safety stock, multi-echelon optimization

#### SCOR Model (Supply Chain Operations Reference)
- **Source**: ASCM (APICS) — international standard
- **Best for**: End-to-end process mapping, benchmarking, gap analysis
- **Six processes**: Plan, Source, Make, Deliver, Return, Enable
- **Outputs**: Process maturity score (1-5), performance benchmarking, improvement identification
- **Metrics**: Perfect Order Fulfillment, Cash-to-Cash Cycle, Return on Fixed Assets, Supply Chain ROI

#### Lean/JIT & Bullwhip Mitigation
- **Source**: Toyota Production System, Womack & Jones (Lean Thinking)
- **Best for**: Flow optimization, waste reduction, demand amplification control
- **Core concepts**: Pull systems, takt time, kanban, heijunka (leveling), value stream mapping
- **Bullwhip indicators**: Order variance > demand variance, batch sizing, information delays
- **Outputs**: Bottleneck identification, flow improvement recommendations, variability reduction strategy
- **Tools**: VSM (Value Stream Mapping), spaghetti diagrams, OEE (Overall Equipment Effectiveness)

#### Supplier Resilience Framework
- **Source**: MIT CTL, HBR resilience research
- **Best for**: Supplier risk assessment, multi-sourcing strategy
- **Dimensions**: Geographic concentration, financial health, capacity concentration, recovery time
- **Outputs**: Risk score per supplier, diversification recommendations, buffer stock strategy
- **Tools**: Supplier scorecard, multi-tier mapping, scenario analysis (what-if disruptions)

### 4. Framework Selection Examples

#### Example 1: Inventory Diagnosis with Excess Stock
```
Case: "Too much stock, stockouts still happening"
→ Primary: ABC + XYZ (segment to find where excess is concentrated)
→ Secondary: Safety Stock Model (are we over-buffering stable items?)
→ Secondary: EOQ (are order quantities too large for low-demand items?)
→ Justification: ABC/XYZ segments the problem; safety stock and EOQ provide policy fixes.
```

#### Example 2: Bullwhip Investigation
```
Case: "Orders swing wildly upstream"
→ Primary: Lean/JIT + Bullwhip analysis
→ Secondary: SCOR Plan-Make-Deliver (map where amplification occurs)
→ Justification: Lean identifies the information flow problems; SCOR benchmarks process maturity.
```

#### Example 3: Supplier Risk
```
Case: "Single supplier in one country — risky?"
→ Primary: SCOR (Source) + Resilience Framework
→ Secondary: Safety Stock Model (buffer while diversifying)
→ Justification: Resilience framework quantifies the risk; safety stock provides protection.
```

### 5. Evidence-Based Selection

Before finalizing, check SECOND-KNOWLEDGE-BRAIN.md and authoritative sources for:
- Recent research validating framework effectiveness for this case type
- Industry-specific adaptations (e.g., perishables, high-tech, automotive)
- Benchmark data to support framework choice

If live search is available, query for:
- "[framework name] [industry] effectiveness study"
- "[case type] best practices [framework]"
- Recent (≤2 years) meta-analyses or systematic reviews

### 6. Output Format

```yaml
framework_selection_result:
  case_type: (from intake)
  selected_frameworks:
    primary:
      name: (framework name)
      source: (authoritative citation)
      justification: (2-3 sentence rationale)
    secondary:
      - name: (framework name)
        trigger: (what challenge triggered this)
        justification: (how it complements primary)
  application_scope:
    scope: (what will be analyzed using these frameworks)
    exclusions: (what's explicitly out of scope)
    data_requirements: (what data is needed for full application)
  evidence_sources:
    - (citation for framework effectiveness)
    - (industry-specific validation if applicable)
  adaptation_notes:
    assumptions: (explicit assumptions if data-limited)
    industry_adjustments: (any industry-specific modifications)
    benchmark_sources: (if using benchmarks for comparison)
```

## Output
A structured result the parent harness (`main.md`) consumes in the research and scoring stages.

## Quality Gate
- [ ] Primary framework selected and justified
- [ ] Secondary frameworks mapped to specific challenges
- [ ] Justification references authoritative sources
- [ ] Application scope clearly defined
- [ ] Adaptation assumptions documented
- [ ] Framework choice aligns with case type and objectives
- [ ] Evidence sources cited (from search or knowledge base)