# SECOND-KNOWLEDGE-BRAIN.md — Smart Supply Chain & Inventory Optimization (SME) (Skill #144)

> Self-improving domain knowledge base. Grown by `tools/knowledge_updater.py` (weekly cron). Newest evidence is preferred per the evidence hierarchy (Systematic Review > Meta-Analysis > RCT > Cohort > Expert Opinion > Blog).

## Core Concepts & Frameworks

### Economic Order Quantity (EOQ) & Reorder Point
**Purpose**: Determine optimal order size and timing to minimize total inventory costs.

**Classic EOQ Formula**:
```
EOQ = √(2DS/H)
Where:
D = Annual demand (units/year)
S = Ordering cost per order ($/order)
H = Holding cost per unit per year ($/unit/year)
```

**Reorder Point (ROP) Formula**:
```
ROP = d × L + Safety Stock
Where:
d = Daily demand (units/day)
L = Lead time (days)
Safety Stock = Z × σd × √L (Z = service factor, σd = demand std dev)
```

**Extensions & Variants**:
- **EOQ with quantity discounts**: Trade-off between price breaks and holding cost
- **EOQ with backorders**: Allow planned stockouts when shortage cost is known
- **EOQ for perishable goods**: Include deterioration rate
- **Joint replenishment**: Coordinate orders for multiple items to share ordering cost
- **Dynamic EOQ**: When demand varies over time (Wagner-Whitin model)

**When to Use**:
- Steady, predictable demand
- Constant lead time
- Independent items (no strong correlations)
- Ordering and holding costs can be estimated

**When NOT to Use**:
- Highly lumpy/intermittent demand (use Newsvendor instead)
- Extremely long or variable lead times
- Items with strong demand correlations

**Best Practice Source**: Silver, Pyke, Peterson (1998) "Inventory Management and Production Planning and Scheduling"

---

### ABC / XYZ Analysis

**ABC Analysis** (Pareto Principle):
- **A-items**: Top 20% of items by annual consumption value → 70-80% of total value
  - Policy: Tight control, frequent review, accurate forecasting, low safety stock
- **B-items**: Middle 30% of items → 15-20% of total value
  - Policy: Moderate control, periodic review, moderate safety stock
- **C-items**: Bottom 50% of items → 5-10% of total value
  - Policy: Minimal control, infrequent review, high safety stock or two-bin

**XYZ Analysis** (Demand Variability):
- **X-items**: Stable demand, coefficient of variation (CV) < 0.5
  - Policy: Statistical forecasting, EOQ applicable
- **Y-items**: Variable demand, CV between 0.5 and 1.0
  - Policy: Hybrid forecasting, safety stock emphasis
- **Z-items**: Volatile/lumpy demand, CV > 1.0
  - Policy: Judgmental forecasting, high safety stock or make-to-order

**Combined ABC-XYZ Matrix**:

| | X (Stable) | Y (Variable) | Z (Volatile) |
|---|-----------|--------------|--------------|
| **A (High value)** | AX: Tight control, EOQ, low SS | AY: Tight control, EOQ+, medium SS | AZ: Tight control, high SS or MTO |
| **B (Medium value)** | BX: Moderate control, EOQ | BY: Moderate control, EOQ+, SS | BZ: Moderate control, high SS |
| **C (Low value)** | CX: Minimal control, two-bin | CY: Minimal control, two-bin+ | CZ: Minimal control, very high SS or consignment |

**Implementation Steps**:
1. Calculate annual consumption value = (annual usage × unit cost) for each SKU
2. Rank SKUs by annual consumption value (descending)
3. Assign A/B/C based on cumulative percentage (A: 0-20%, B: 20-50%, C: 50-100%)
4. Calculate demand CV = (standard deviation / mean) for each SKU
5. Assign X/Y/Z based on CV thresholds (X: <0.5, Y: 0.5-1.0, Z: >1.0)
6. Apply policy matrix above

**Best Practice Source**: ASCM (APICS) Body of Knowledge, various industry implementations

---

### Safety Stock & Service Level Modeling

**Purpose**: Quantify buffer inventory to achieve target service levels despite demand and lead time variability.

**Service Level Definitions**:
- **Cycle Service Level (CSL)**: Probability of not stocking out during lead time
  - P(demand during lead time ≤ reorder point)
  - Used for: Capital-intensive items, customer-facing SKUs
- **Fill Rate (FR)**: Percentage of demand satisfied from stock
  - (1 - expected shortage per order cycle)
  - Used for: High-volume items, make-to-stock environments

**Safety Stock Formulas**:

**Basic Model** (demand variability only):
```
Safety Stock = Z × σd × √L
Where:
Z = Service factor from normal distribution
  (95% CSL → Z=1.65, 99% CSL → Z=2.33, 90% CSL → Z=1.28)
σd = Standard deviation of daily demand
L = Lead time in days
```

**Advanced Model** (demand and lead time variability):
```
Safety Stock = Z × √(σd² × L + d² × σL²)
Where:
σL = Standard deviation of lead time
d = Average daily demand
```

**Service Level - Cost Trade-off**:
```
Total Cost = Holding Cost + Shortage Cost
Holding Cost = (Safety Stock + Cycle Stock) × Holding Cost per Unit
Shortage Cost = (1 - Service Level) × Demand × Shortage Cost per Unit

Optimal Service Level balances holding cost vs. shortage cost
```

**Service Level Selection Guidelines**:
| Item Type | Target Fill Rate | Target CSL | Rationale |
|-----------|------------------|-------------|-----------|
| A-items, critical | 98-99% | 95-97% | High value, customer impact |
| A-items, non-critical | 95-97% | 90-95% | Balance cost and service |
| B-items | 90-95% | 85-90% | Moderate value, acceptable risk |
| C-items | 85-90% | 80-85% | Low value, prioritize flow |

**Best Practice Source**: Silver, Pyke, Peterson (1998), Supply Chain Council

---

### SCOR Model (Supply Chain Operations Reference)

**Purpose**: End-to-end supply chain process assessment, benchmarking, and improvement.

**Six Core Processes**:
1. **Plan**: Demand and supply planning, balancing resources with demand
2. **Source**: Supplier selection, procurement, incoming material management
3. **Make**: Production scheduling, manufacturing, testing, packaging
4. **Deliver**: Order management, warehousing, transportation, distribution
5. **Return**: Reverse logistics, warranty, defective product management
6. **Enable**: Support processes: HR, IT, facilities, compliance, risk management

**Performance Attributes**:
- **Reliability**: Perfect Order Fulfillment (on-time, in-full, damage-free, correct documentation)
- **Responsiveness**: Order Fulfillment Cycle Time, Cash-to-Cash Cycle Time
- **Agility**: Upside Supply Chain Flexibility, Supply Chain Risk Management
- **Cost**: Total Cost to Serve, Return on Supply Chain Fixed Assets
- **Asset Management**: Cash-to-Cash Cycle Time, Return on Working Capital

**Maturity Levels** (1-5):
- Level 1: Ad-hoc, undefined processes
- Level 2: Defined processes, some documentation
- Level 3: Standardized processes, measured
- Level 4: Integrated processes, optimized
- Level 5: Extended processes, external collaboration

**Key Metrics**:
- **Perfect Order Fulfillment**: % of orders meeting all customer requirements
- **Cash-to-Cash Cycle Time**: Days from paying suppliers to receiving payment from customers
- **Return on Supply Chain Fixed Assets**: Supply chain revenue / supply chain fixed assets
- **Supply Chain ROI**: (Revenue - Cost) / Supply Chain Cost

**Best Practice Source**: ASCM (APICS) SCOR model documentation

---

### Lean / JIT & Bullwhip Mitigation

**Lean Principles** (Womack & Jones):
1. **Specify Value**: From customer's perspective
2. **Identify the Value Stream**: Map all activities, eliminate waste
3. **Create Flow**: Eliminate bottlenecks and interruptions
4. **Establish Pull**: Produce only what customer demands
5. **Pursue Perfection**: Continuous improvement (Kaizen)

**Eight Wastes** (DOWNTIME):
- **D**efects: Rework, scrap, quality issues
- **O**verproduction: Making more than needed (worst waste)
- **W**aiting: Idle time, delays
- **N**on-utilized talent: Not using employee skills
- **T**ransportation: Moving materials unnecessarily
- **I**nventory: Excess stock (safety stock beyond need)
- **M**otion: Unnecessary human movement
- **E**xtra-processing: Work adding no customer value

**Value Stream Mapping (VSM)**:
- **Current State Map**: Map flow, identify waste, calculate takt time
- **Takt Time**: Available production time / Customer demand rate
- **Future State Map**: Design improved flow, eliminate waste
- **Implementation Plan**: Execute changes, measure improvements

**Pull Systems (Kanban)**:
- **Two-bin system**: Simple visual pull for C-items
- **Kanban cards**: Signal for replenishment at buffer consumption
- **Supermarket**: Finished goods supermarket for mixed-model production
- **Heijunka**: Production leveling to smooth demand

**Bullwhip Effect** (Demand Amplification):
```
Customer Demand Variance: σ²_customer
Retailer Order Variance: σ²_retailer ≥ σ²_customer
Wholesaler Order Variance: σ²_wholesaler ≥ σ²_retailer
Manufacturer Order Variance: σ²_manufacturer ≥ σ²_wholesaler

Amplification Ratio = σ²_manufacturer / σ²_customer
Typical ratio: 2:1 to 5:1 in poorly coordinated chains
```

**Bullwhip Causes**:
1. **Demand forecast updating**: Each stage adds safety buffer
2. **Order batching**: Consolidating orders creates spikes
3. **Price fluctuations**: Forward buying during promotions
4. **Rationing gaming**: Customers order more than needed during shortages

**Bullwhip Mitigation**:
- **Information sharing**: Real-time demand data across supply chain
- **Coordinate replenishment**: Vendor-managed inventory (VMI), CPFR
- **Everyday low prices (EDLP)**: Eliminate promotional spikes
- **Allocation based on past sales**: Prevent gaming during shortages
- **Reduce lead times**: Less forecast horizon needed

**Best Practice Source**: Womack & Jones "Lean Thinking", Lee et al. HBR 1997 "The Bullwhip Effect in Supply Chains"

---

## Inventory Efficiency Benchmarks

**Inventory Turnover by Industry** (median, from ASCM and industry reports):

| Industry | Median Turns | Top Quartile | Bottom Quartile |
|----------|--------------|--------------|-----------------|
| Manufacturing (durable goods) | 4.0 | 6.0 | 2.5 |
| Manufacturing (non-durable) | 5.5 | 8.0 | 3.5 |
| Distribution (wholesale) | 5.5 | 8.0 | 3.5 |
| Retail (non-perishable) | 6.0 | 9.0 | 4.0 |
| Retail (perishable/grocery) | 12.0 | 18.0 | 8.0 |
| Electronics/Technology | 8.0 | 12.0 | 5.0 |
| Automotive (aftermarket) | 4.5 | 7.0 | 3.0 |
| Pharmaceuticals | 3.5 | 5.5 | 2.5 |

**Service Level Benchmarks**:
| Industry | Typical Fill Rate Target | Typical CSL Target |
|----------|--------------------------|-------------------|
| Make-to-stock (consumer goods) | 95-98% | 90-95% |
| Make-to-order (custom) | 85-90% | 80-85% |
| Spare parts (critical) | 95-99% | 95-97% |
| Spare parts (non-critical) | 85-90% | 80-85% |
| Retail (fashion) | 90-95% | 85-90% |
| Retail (basic) | 95-98% | 90-95% |

**Obsolescence Benchmarks**:
| Industry | Healthy Obsolescence | Warning Level |
|----------|---------------------|---------------|
| Electronics/Technology | <5% of value | >10% of value |
| Fashion/Apparel | <8% of value | >15% of value |
| Food/Beverage | <3% of value | >8% of value |
| Industrial/Manufacturing | <5% of value | >12% of value |

**Best Practice Source**: ASCM benchmarks, Gartner industry reports, various industry associations

---

## Demand Forecasting Best Practices

**Forecasting Method Selection**:

| Demand Pattern | Best Method | When to Use |
|----------------|-------------|-------------|
| Stable, flat demand | Simple moving average, exponential smoothing | High volume, low variability |
| Trend pattern | Double exponential smoothing (Holt's) | Consistent upward/downward trend |
| Seasonal pattern | Triple exponential smoothing (Holt-Winters) | Clear seasonal patterns |
| Intermittent/lumpy | Croston's method, TSB (Teunter-Syntetos-Babai) | Many zero-demand periods |
| New product | Analogous forecasting, phase-in curve | No history, similar products exist |
| Promotional | Event models, lift modeling | Regular promotions affect demand |

**Forecast Accuracy Assessment**:
- **MAPE** (Mean Absolute Percentage Error): Average of |(actual - forecast) / actual|
  - <10%: Excellent | 10-20%: Good | 20-30%: Fair | >30%: Poor
- **MAD** (Mean Absolute Deviation): Average of |actual - forecast| (same units as demand)
- **Bias** (Mean Error): Average of (actual - forecast), should be near zero

**Forecast Improvement Strategies**:
1. **Collaborative forecasting**: Include sales, marketing, operations input
2. **Customer inputs**: Share forecasts with key customers for validation
3. **Multi-tier forecasting**: Aggregate then disaggregate for better accuracy
4. **Forecast value add**: Track where manual adjustments improve vs. harm accuracy
5. **Exception management**: Focus forecasting effort on high-impact items

**Best Practice Source**: Supply Chain Council, various forecasting textbooks

---

## Supplier Risk & Resilience Management

**Supplier Risk Assessment Framework**:

| Risk Dimension | Assessment Questions | Mitigation Strategies |
|-----------------|---------------------|----------------------|
| **Financial** | Credit rating, payment history, financial health | Financial covenants, payment terms, escrow |
| **Geographic** | Country risk, natural disaster exposure, geopolitical | Multi-sourcing, regional diversification |
| **Concentration** | % of spend, dependency on single supplier | Dual sourcing, capacity development |
| **Capacity** | Production capacity, utilization rates, flexibility | Capacity reservations, volume commitments |
| **Quality** | Quality metrics, certification, defect rates | Quality agreements, incoming inspection |
| **Lead Time** | Lead time reliability, on-time delivery performance | Buffer stock, expediting alternatives |

**Multi-Sourcing Strategy**:
- **Critical items**: Dual-source from different regions (70/30 or 60/40 split)
- **Important items**: Single-source with backup supplier identified
- **Non-critical items**: Single-source acceptable with buffer stock

**Business Continuity Planning**:
1. **Risk identification**: Map critical suppliers and failure scenarios
2. **Impact assessment**: Quantify effect of disruptions (revenue, cost, service)
3. **Mitigation planning**: Develop strategies for each risk
4. **Response protocols**: Define actions when disruptions occur
5. **Testing and updating**: Regularly review and update plans

**Resilience vs. Efficiency Trade-off**:
- Efficiency: Minimize inventory, maximize utilization, single-source
- Resilience: Buffer stock, excess capacity, multi-source
- Optimal balance: Resilience investment vs. expected disruption cost

**Best Practice Source**: MIT CTL research, HBR resilience articles, ISO 31000 risk management

---

## Total Cost of Ownership (TCO) in Supply Chain

**TCO Components for Inventory Decisions**:

**Purchase Price**:
- Unit cost, volume discounts, payment terms
- Price protection, freight terms

**Ordering Costs**:
- Purchasing labor, approval processes
- Receiving, inspection, put-away

**Holding Costs** (typically 15-35% of inventory value annually):
- Capital cost (cost of capital, typically 8-15%)
- Storage cost (warehouse space, utilities)
- Insurance, taxes
- Obsolescence, shrinkage, damage

**Stockout Costs**:
- Lost sales (margin + customer lifetime value)
- Expediting costs (premium freight, overtime)
- Penalty costs, contract penalties
- Customer dissatisfaction, reputational damage

**Quality Costs**:
- Incoming inspection, returns processing
- Rework, scrap, warranty claims
- Supplier corrective action costs

**TCO Formula Example**:
```
TCO per unit = Purchase Price + (Ordering Cost / Order Quantity)
            + Holding Cost per Unit per Year × Average Inventory Time
            + Stockout Cost per Unit × Stockout Probability
            + Quality Cost per Unit
```

**Application**:
- Use TCO instead of unit price for supplier selection
- Consider TCO for make-vs-buy decisions
- Optimize order quantities using TCO, not just purchase price

**Best Practice Source**: ASCM TCO framework, various procurement handbooks

---

## Analytical Frameworks Application Guide

**Case Type → Framework Selection**:

| User Request | Primary Framework | Secondary Frameworks | Key Metrics |
|--------------|-------------------|---------------------|-------------|
| "Too much stock but still stock out" | ABC + XYZ | Safety Stock, EOQ | Turns, stockout rate, obsolete % |
| "What reorder point for my top SKU?" | EOQ + Safety Stock | Service Level Model | Lead time, demand variability, service target |
| "Orders swing wildly upstream" | Lean/JIT + Bullwhip | SCOR Plan-Make-Deliver | Order variance, demand variance, information delays |
| "Single supplier - too risky?" | Resilience Framework | SCOR Source, Safety Stock | Supplier concentration, geographic risk, spend % |
| "How to reduce lead times?" | Lean + VSM | TOC, Drum-Buffer-Rope | Cycle time, bottleneck identification, flow efficiency |
| "Optimize for working capital" | EOQ + ABC | TCO, Turns | Carrying cost, order cost, inventory value |

---

## Authoritative Data Sources

**Primary Sources** (for WebSearch/WebFetch):
- **ASCM (APICS)**: https://www.ascm.org — Supply chain operations, inventory management
- **Gartner**: https://www.gartner.com/en/supply-chain — Industry research, magic quadrants
- **McKinsey**: https://www.mckinsey.com/industries/supply-chain — Strategy, best practices
- **ISO**: https://www.iso.org — ISO 28000, ISO 31000 standards
- **MIT CTL**: https://scmr.mit.edu — Research, resilience frameworks
- **HBR**: https://hbr.org/topic/operations — Bullwhip, strategy articles

**Academic Sources** (ArXiv categories):
- **math.OC**: Operations research, optimization
- **econ.GN**: Games, networks, supply chain economics

**Industry Publications**:
- Supply Chain Management Review
- Journal of Operations Management
- International Journal of Production Economics
- Production and Operations Management

---

## Knowledge Update Log

### 2026-07-02 — Knowledge Base Initialization
- Added comprehensive framework documentation for EOQ, ABC/XYZ, Safety Stock, SCOR, Lean
- Added industry benchmarks for turns, service levels, obsolescence
- Added forecasting best practices and method selection guide
- Added supplier risk and resilience framework
- Added TCO framework for supply chain decisions
- Added analytical framework application guide

### Auto-crawl Entries (appended by tools/knowledge_updater.py)
<!-- Future entries will be appended here by the automated crawler -->

---

## Quick Reference: Scoring Calculations

**Inventory Efficiency Score** (25% weight):
```python
score = (
    turns_component * 0.35 +
    policy_alignment * 0.30 +
    obsolescence_component * 0.20 +
    classification_component * 0.15
)
turns_component = min(100, (actual_turns / benchmark_turns) * 100)
policy_alignment = pct_SKUs_with_policy * 100
obsolescence = max(0, 100 - obsolete_pct * 5)
classification = pct_SKUs_classified * 100
```

**Service Level Score** (20% weight):
```python
score = (
    fill_rate * 100 * 0.50 +
    stockout_component * 0.30 +
    consistency_component * 0.20
)
stockout_component = max(0, 100 - stockout_rate * 10)
```

**Forecast Quality Score** (20% weight):
```python
score = (
    accuracy * 0.40 +
    method_score * 0.25 +
    segmentation * 0.20 +
    visibility * 0.15
)
accuracy = max(0, 100 - MAPE * 2.5)
method_score = 100 if statistical/ML else 70 if hybrid else 40
```

**Flow Efficiency Score** (20% weight):
```python
score = (
    cycle_time * 0.35 +
    bottleneck * 0.30 +
    waste * 0.20 +
    pull * 0.15
)
flow_efficiency = value_add_time / total_lead_time * 100
cycle_time = flow_efficiency * 3.33
bottleneck = 100 if managed else 70 if identified else 40
```

**Resilience & Cost Score** (15% weight):
```python
score = (
    diversification * 0.35 +
    geographic * 0.25 +
    cost_modeling * 0.25 +
    planning * 0.15
)
diversification = 100 - single_source_spend_pct * 0.8
geographic = 100 if 3+ regions else 70 if 2 else 40
cost_modeling = 100 if TCO else 70 if landed cost else 40
```

---

## Common Calculations Reference

**EOQ Example**:
```
Annual demand (D) = 10,000 units
Ordering cost (S) = $50 per order
Holding cost (H) = $10 per unit per year

EOQ = √(2 × 10,000 × 50 / 10) = √(1,000,000) = 1,000 units

Annual ordering cost = (10,000 / 1,000) × $50 = $500
Annual holding cost = (1,000 / 2) × $10 = $500
Total annual cost = $1,000
```

**Safety Stock Example**:
```
Daily demand = 100 units, std dev = 20 units
Lead time = 10 days
Target service level = 95% (Z = 1.65)

Safety stock = 1.65 × 20 × √10 = 1.65 × 20 × 3.16 = 104 units
Reorder point = 100 × 10 + 104 = 1,104 units
```

**Turnover Calculation**:
```
Annual COGS = $5,000,000
Average inventory value = $1,000,000

Inventory turns = $5,000,000 / $1,000,000 = 5.0 turns
Days of supply = 365 / 5.0 = 73 days
```

---

## Implementation Checklist

**When Implementing Improvements**:

### Phase 1: Data Collection (Weeks 1-2)
- [ ] Gather 12 months of historical transaction data
- [ ] Calculate baseline metrics (turns, stockouts, forecast accuracy)
- [ ] Perform ABC and XYZ analysis
- [ ] Map current supply chain processes

### Phase 2: Quick Wins (Weeks 3-6)
- [ ] Implement ABC-based policy differentiation
- [ ] Set up safety stock calculations for A-items
- [ ] Establish basic forecast accuracy tracking
- [ ] Identify and address most critical bottlenecks

### Phase 3: Systematic Improvements (Weeks 7-16)
- [ ] Deploy EOQ-based ordering for A and B items
- [ ] Implement pull system (kanban) where appropriate
- [ ] Develop supplier risk assessment
- [ ] Establish TCO-based supplier evaluation
- [ ] Launch collaborative forecasting with key customers

### Phase 4: Optimization (Weeks 17+)
- [ ] Implement advanced forecasting methods
- [ ] Deploy multi-echelon optimization if applicable
- [ ] Establish continuous improvement culture
- [ ] Regular performance reviews and adjustments

---

## Evidence Hierarchy for Research

**When conducting research, prioritize sources in this order**:

1. **Systematic Reviews & Meta-Analyses**: Highest evidence quality
   - Look for: "systematic review", "meta-analysis", "literature review"
   - Sources: Academic journals, Cochrane Library

2. **RCTs and Controlled Experiments**:
   - Look for: A/B testing, field experiments, randomized trials
   - Sources: Operations research journals

3. **Cohort Studies and Industry Surveys**:
   - Look for: Large-scale surveys, industry benchmarks
   - Sources: Gartner, McKinsey, ASCM surveys

4. **Expert Opinion and Best Practices**:
   - Look for: Frameworks, standards, practitioner guidelines
   - Sources: ASCM, ISO, APICS body of knowledge

5. **Blog Posts and Vendor White Papers** (lowest priority):
   - Use only for orientation, not as primary evidence
   - Verify claims against higher-quality sources

---

## Template Library

### ABC Analysis Output Template
```markdown
## ABC Analysis Results

**Total SKUs**: {total_skus}
**Total Annual Value**: ${total_value}

| Class | SKUs | % of SKUs | Annual Value | % of Value | Policy |
|-------|------|-----------|--------------|------------|--------|
| A | {a_skus} | {a_pct}% | ${a_value} | {a_value_pct}% | {a_policy} |
| B | {b_skus} | {b_pct}% | ${b_value} | {b_value_pct}% | {b_policy} |
| C | {c_skus} | {c_pct}% | ${c_value} | {c_value_pct}% | {c_policy} |

**Recommendations**:
{abc_recommendations}
```

### Improvement Roadmap Template
```markdown
## Prioritized Improvement Recommendations

| Priority | Recommendation | Impact | Effort | Timeline | Dependencies |
|----------|----------------|--------|--------|----------|--------------|
| {priority_band} | {title} | {impact}/100 | {effort}/100 | {timeline} | {deps} |

**Quick Wins** (Priority: Critical/High, Effort < 50):
{quick_wins_list}

**Foundation Projects** (Months 2-4):
{foundation_list}

**Advanced Initiatives** (Months 5+):
{advanced_list}
```

---

*This knowledge base is continuously updated. Last comprehensive update: 2026-07-02*
