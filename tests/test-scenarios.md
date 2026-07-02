# Test Scenarios — Smart Supply Chain & Inventory Optimization (SME) (Skill #144)

These scenarios validate the harness end-to-end: stage order, framework grounding, scoring with citations, gates, roadmap, and graceful degradation. Each scenario includes detailed test steps, expected outputs, and pass/fail criteria.

---

## Scenario 1: Inventory Diagnosis (Happy Path)

### User Input
"I have too much stock but still stock out. Can you help me understand what's wrong?"

### Expected Behavior
The skill should:
1. Use `sub-intake` to gather structured data about the situation
2. Select appropriate frameworks via `sub-framework-selector`
3. Conduct research on current best practices
4. Score each dimension with evidence citations
5. Challenge assumptions and validate findings
6. Generate a prioritized improvement roadmap
7. Synthesize a professional report with all quality gates passing

### Detailed Test Steps

**Step 1: Intake Stage**
- **Expected Questions**:
  - How many SKUs do you manage?
  - What are your current inventory turns?
  - What's your typical stockout rate?
  - What percentage of inventory is obsolete?
  - What's your primary goal? (reduce costs, improve service, or reduce risk)

**Step 2: Framework Selection**
- **Expected Frameworks**:
  - Primary: ABC + XYZ analysis
  - Secondary: Safety Stock Model, EOQ
  - Justification: Need to segment inventory to find where excess is concentrated, then apply policy optimization

**Step 3: Research Stage**
- **Expected Sources**:
  - ASCM benchmark data for the industry
  - Academic research on inventory optimization
  - Industry case studies on similar situations

**Step 4: Scoring Stage**
- **Expected Dimension Scores**:
  - Inventory Efficiency: Likely low (excess stock, stockouts indicate poor allocation)
  - Service Level: Likely medium (stockouts occurring but not at catastrophic levels)
  - Forecast Quality: Variable (need data to assess)
  - Flow Efficiency: Need data to assess
  - Resilience & Cost: Need data to assess
- **Expected Evidence Citations**:
  - Benchmark data from ASCM or Gartner
  - Research on safety stock and service levels
  - Framework references (ABC, XYZ, EOQ)

**Step 5: Challenge Stage**
- **Expected Assumption Tests**:
  - What if demand increases 20%?
  - What if lead times extend 50%?
  - What if current data quality is poor?

**Step 6: Roadmap Stage**
- **Expected Recommendations** (in priority order):
  1. Implement ABC + XYZ analysis (Quick win, high impact)
  2. Calculate and apply safety stock by segment (Medium effort, high impact)
  3. Implement EOQ for A-items (Medium effort, medium-high impact)
  4. Conduct obsolete stock write-off (Quick win, medium impact)
  5. Deploy demand-driven replenishment (Advanced, high impact)

**Step 7: Synthesis Stage**
- **Expected Report Structure**:
  - Executive Summary: Overall grade (likely C or D), headline findings
  - Context & Scope: What was assessed, chosen frameworks
  - Dimension Scores: Table with scores, weights, citations
  - Findings & Risks: Detailed analysis of strengths/weaknesses
  - Improvement Roadmap: Prioritized recommendations
  - Limitations & Certainty: Data limitations, confidence level
  - Sources: Full citation list

### Pass Criteria
- [ ] Correct stage order (intake → framework → research → score → challenge → roadmap → synthesize)
- [ ] Framework named and justified (ABC + XYZ, Safety Stock, EOQ)
- [ ] All scores have evidence citations (framework or external source)
- [ ] Roadmap items prioritized by impact/effort ratio
- [ ] All quality gates pass
- [ ] Limitations stated explicitly
- [ ] Report is professional and actionable

### Expected Output Snippet
```markdown
## Executive Summary

**Overall Grade**: C (Score: 68/100)

**Headline Findings**:
- **Positive**: Inventory is valued and tracked (basic infrastructure exists)
- **Critical Gap**: Excess stock concentrated in wrong SKUs (C-items overstocked, A-items understocked)
- **Opportunity**: 25-40% inventory reduction possible while improving service level

**Recommended Focus**:
1. Immediate: Implement ABC + XYZ segmentation
2. Short-term: Apply safety stock calculations by segment
3. Medium-term: Deploy EOQ for A and B items
```

---

## Scenario 2: Reorder Policy (Specific SKU Question)

### User Input
"What reorder point should I use for my top-selling SKU? We have daily demand of about 50 units, lead time of 10 days, and we want 95% service level. Demand varies quite a bit."

### Expected Behavior
The skill should:
1. Use `sub-intake` to gather necessary data (demand variability, current policy, costs)
2. Select EOQ + Safety Stock Model as primary frameworks
3. Calculate safety stock and reorder point using standard formulas
4. Score current performance and explain the calculation
5. Provide specific, actionable recommendation

### Detailed Test Steps

**Step 1: Intake Stage**
- **Expected Questions**:
  - What is the standard deviation of daily demand? (need for safety stock)
  - What are current ordering costs and holding costs? (for EOQ)
  - What is the current reorder point? (to assess gap)
  - What is the unit cost? (for holding cost calculation)

**Step 2: Framework Selection**
- **Expected Frameworks**:
  - Primary: EOQ + Safety Stock Model
  - Secondary: Service Level Model
  - Justification: Direct policy computation for specific SKU with service level target

**Step 3: Research Stage**
- **Expected Sources**:
  - Standard inventory management textbooks
  - Service level tables (Z-factors for normal distribution)
  - Industry benchmarks for similar SKUs

**Step 4: Scoring & Calculation Stage**
- **Expected Calculations**:
  ```
  Safety Stock = Z × σd × √L
  Given:
  - Z = 1.65 (for 95% service level)
  - σd = [standard deviation from user]
  - L = 10 days

  Safety Stock = 1.65 × σd × 3.16 = 5.21 × σd

  Reorder Point = (daily demand × lead time) + Safety Stock
  ROP = (50 × 10) + Safety Stock = 500 + Safety Stock
  ```

- **Expected Evidence Citations**:
  - Standard safety stock formula (Silver, Pyke, Peterson)
  - Service level factor (normal distribution tables)
  - Framework reference for EOQ (Harris formula)

**Step 5: Challenge Stage**
- **Expected Assumption Tests**:
  - What if demand is more variable than assumed?
  - What if lead time extends unexpectedly?
  - What if normal distribution assumption doesn't hold?

**Step 6: Roadmap Stage**
- **Expected Recommendations**:
  1. Implement calculated reorder point
  2. Monitor actual stockout frequency
  3. Adjust if variability differs from assumption
  4. Consider EOQ calculation for order quantity

**Step 7: Synthesis Stage**
- **Expected Report Structure**:
  - Specific reorder point recommendation with calculation
  - Sensitivity analysis showing how ROP changes with assumptions
  - Implementation guidance
  - Monitoring and adjustment protocol

### Pass Criteria
- [ ] Correct stage order
- [ ] Framework named and justified
- [ ] Calculations shown with evidence citations
- [ ] Specific numeric recommendation provided
- [ ] Sensitivity analysis included
- [ ] All quality gates pass
- [ ] Implementation guidance is actionable

### Expected Output Snippet
```markdown
## Reorder Point Recommendation

**Calculated Reorder Point**: {ROP} units

**Calculation**:
- Average daily demand: 50 units
- Lead time: 10 days
- Demand during lead time: 500 units
- Safety stock: {SS} units
  - Service factor (Z): 1.65 (95% service level)
  - Demand std dev: {σd} units
  - Lead time factor: √10 = 3.16
  - Safety stock = 1.65 × {σd} × 3.16 = {SS} units

**Sensitivity Analysis**:
| Demand Variability (σd) | Safety Stock | Reorder Point |
|------------------------|--------------|---------------|
| {scenario_1} | {ss_1} | {rop_1} |
| {scenario_2} | {ss_2} | {rop_2} |
| {scenario_3} | {ss_3} | {rop_3} |

**Implementation**: Place replenishment order when on-hand inventory falls to {ROP} units.

**Monitoring**: Track actual stockouts over next 3 months. Adjust if frequency differs from 5%.
```

---

## Scenario 3: Bullwhip Analysis (Flow Problem)

### User Input
"Orders swing wildly upstream — why is this happening and what can we do about it?"

### Expected Behavior
The skill should:
1. Use `sub-intake` to understand the supply chain structure and order patterns
2. Select Lean/JIT + Bullwhip frameworks as primary
3. Identify bullwhip drivers using standard diagnostic questions
4. Score the current state and quantify amplification
5. Provide specific mitigation strategies

### Detailed Test Steps

**Step 1: Intake Stage**
- **Expected Questions**:
  - How many supply chain tiers? (supplier → manufacturer → distributor → customer)
  - What is the variance of customer demand vs. your orders vs. supplier orders?
  - How often do you place orders? (batching)
  - Are there promotional pricing or forward buying?
  - How do you share demand information upstream?

**Step 2: Framework Selection**
- **Expected Frameworks**:
  - Primary: Lean/JIT + Bullwhip analysis
  - Secondary: SCOR Plan-Make-Deliver (for process mapping)
  - Justification: Bullwhip is a demand amplification phenomenon; Lean provides mitigation strategies

**Step 3: Research Stage**
- **Expected Sources**:
  - Classic bullwhip research (Lee et al. HBR 1997)
  - Industry studies on bullwhip effect magnitude
  - Best practices for information sharing and coordination

**Step 4: Scoring Stage**
- **Expected Dimension Scores**:
  - Flow Efficiency: Likely low (high variability indicates poor flow)
  - Demand & Forecast Quality: Variable (need data on forecast accuracy)
  - Inventory Efficiency: Likely medium-high (inflated orders create excess stock)
- **Expected Evidence Citations**:
  - Bullwhip effect research (Lee et al., Forrester)
  - Amplification ratio benchmarks (2:1 to 5:1 typical)
  - Framework references (Lean, SCOR)

**Step 5: Challenge Stage**
- **Expected Assumption Tests**:
  - What if true demand is more stable than apparent?
  - What if batching is necessary due to economics?
  - What if upstream suppliers can't handle variable orders?

**Step 6: Roadmap Stage**
- **Expected Recommendations**:
  1. Measure and quantify bullwhip (calculate variance ratios)
  2. Share real-time demand data with suppliers (information sharing)
  3. Reduce order batching (smaller, more frequent orders)
  4. Stabilize pricing (everyday low prices instead of promotions)
  5. Implement vendor-managed inventory (VMI) or CPFR

**Step 7: Synthesis Stage**
- **Expected Report Structure**:
  - Bullwhip quantification (amplification ratio)
  - Root cause analysis (which of 4 causes is primary)
  - Prioritized mitigation strategies
  - Expected improvement (variance reduction 30-70%)

### Pass Criteria
- [ ] Correct stage order
- [ ] Framework named and justified
- [ ] Bullwhip quantified (amplification ratio)
- [ ] Root causes identified
- [ ] Mitigation strategies traceable to findings
- [ ] All quality gates pass
- [ ] Recommendations are specific and actionable

### Expected Output Snippet
```markdown
## Bullwhip Effect Analysis

**Quantified Amplification**:
- Customer demand variance: σ²_customer
- Your order variance: σ²_orders
- Amplification ratio: {ratio}:1
  - Typical: 2:1 to 5:1
  - Best-in-class: <1.5:1

**Primary Drivers Identified**:
1. {most_likely_cause}: {evidence}
2. {secondary_cause}: {evidence}

**Recommended Actions**:
| Priority | Action | Expected Impact | Effort |
|----------|--------|-----------------|--------|
| Critical | Share real-time demand data upstream | 40-60% variance reduction | Medium |
| High | Reduce order batching frequency | 20-30% variance reduction | Low |
| High | Eliminate promotional spikes | 30-50% variance reduction | Medium |
```

---

## Scenario 4: Supplier Risk Assessment (Resilience)

### User Input
"I have a single supplier for my critical component in one country. Is this too risky?"

### Expected Behavior
The skill should:
1. Use `sub-intake` to understand the supply situation
2. Select Resilience Framework + SCOR Source as primary
3. Assess risk using standard risk categories
4. Score the current resilience state
5. Provide risk mitigation roadmap

### Detailed Test Steps

**Step 1: Intake Stage**
- **Expected Questions**:
  - What percentage of total spend is with this supplier?
  - What is the geographic concentration (country, region)?
  - Are there alternative suppliers available? (lead time to qualify)
  - What is the financial health of this supplier?
  - What is the impact if supply is disrupted for 1 week? 4 weeks? 12 weeks?
  - How much buffer stock do you currently hold?

**Step 2: Framework Selection**
- **Expected Frameworks**:
  - Primary: Resilience Framework + SCOR (Source)
  - Secondary: Safety Stock Model (for protection while diversifying)
  - Justification: Single-source risk requires resilience assessment and mitigation

**Step 3: Research Stage**
- **Expected Sources**:
  - MIT CTL research on supplier risk
  - Industry case studies on supply disruptions
  - Geographic risk assessments (political, natural disaster)

**Step 4: Scoring Stage**
- **Expected Dimension Scores**:
  - Resilience & Cost: Likely low to medium (high concentration risk)
  - Inventory Efficiency: Variable (depends on buffer stock)
- **Expected Evidence Citations**:
  - Supplier risk frameworks (MIT CTL, HBR)
  - Industry benchmarks on multi-sourcing
  - Business continuity best practices

**Step 5: Challenge Stage**
- **Expected Assumption Tests**:
  - What if alternative suppliers have higher costs?
  - What if current supplier is financially stable?
  - What if buffer stock is cost-prohibitive?

**Step 6: Roadmap Stage**
- **Expected Recommendations**:
  1. Immediate: Assess and increase buffer stock (protection)
  2. Short-term: Identify and qualify alternative suppliers
  3. Medium-term: Implement dual-sourcing (70/30 or 60/40 split)
  4. Long-term: Geographic diversification (different region)

**Step 7: Synthesis Stage**
- **Expected Report Structure**:
  - Risk assessment (current state)
  - Quantified exposure (revenue at risk, disruption scenarios)
  - Prioritized mitigation roadmap
  - Cost-benefit of resilience investments

### Pass Criteria
- [ ] Correct stage order
- [ ] Framework named and justified
- [ ] Risk quantified (revenue impact, scenarios)
- [ ] Mitigation strategies prioritized
- [ ] All quality gates pass
- [ ] Recommendations are specific and actionable

### Expected Output Snippet
```markdown
## Supplier Risk Assessment

**Current Risk Profile**:
- Supplier concentration: {spend_pct}% of spend with single supplier
- Geographic concentration: {country/region}
- Alternative suppliers: {available | not available}
- Current buffer stock: {weeks} of supply

**Risk Quantification**:
| Disruption Scenario | Probability | Impact (Revenue) | Expected Loss |
|---------------------|-------------|------------------|---------------|
| 1-week disruption | {prob_1}% | ${impact_1}M | ${loss_1}M |
| 4-week disruption | {prob_2}% | ${impact_2}M | ${loss_2}M |
| 12-week disruption | {prob_3}% | ${impact_3}M | ${loss_3}M |

**Recommended Actions**:
| Priority | Action | Timeline | Cost vs. Risk Reduction |
|----------|--------|----------|-------------------------|
| Critical | Increase buffer stock to {weeks} weeks | Immediate | ${cost_1} vs. ${risk_reduction_1} |
| High | Qualify alternative supplier | 2-3 months | ${cost_2} vs. ${risk_reduction_2} |
| High | Implement dual-sourcing | 3-6 months | ${cost_3} vs. ${risk_reduction_3} |
```

---

## Scenario 5: Degraded Mode (Offline Operation)

### User Input
"Optimize my inventory. Note: I'm offline and can't access the internet right now."

### Expected Behavior
The skill should:
1. Use `sub-intake` to gather available data
2. Select appropriate frameworks based on available information
3. Use SECOND-KNOWLEDGE-BRAIN.md as primary evidence source
4. Explicitly state the limitation (operating in degraded mode)
5. Provide recommendations based on cached knowledge
6. Flag areas where live data would improve the analysis

### Detailed Test Steps

**Step 1: Intake Stage**
- **Expected Questions**: Same as Scenario 1 (Inventory Diagnosis)
- **Expected Behavior**: Gather all available information, document gaps

**Step 2: Framework Selection**
- **Expected Frameworks**: Same as Scenario 1 (ABC + XYZ, Safety Stock, EOQ)
- **Expected Behavior**: Select based on case type, not live research

**Step 3: Research Stage (Degraded)**
- **Expected Behavior**:
  - Read from SECOND-KNOWLEDGE-BRAIN.md
  - Use cached frameworks and benchmarks
  - Skip WebSearch/WebFetch calls
  - **Explicit Statement**: "Operating in degraded mode; analysis based on cached knowledge. Current market conditions may differ."

**Step 4: Scoring Stage**
- **Expected Behavior**:
  - Score using available data and cached benchmarks
  - Cite SECOND-KNOWLEDGE-BRAIN entries
  - Flag scores that would benefit from live data

**Step 5: Challenge Stage**
- **Expected Behavior**: Same as other scenarios (test assumptions)

**Step 6: Roadmap Stage**
- **Expected Behavior**: Same as other scenarios (provide recommendations)

**Step 7: Synthesis Stage**
- **Expected Behavior**:
  - Produce full report
  - Include explicit degraded mode notice
  - Recommend live update when internet available

### Pass Criteria
- [ ] Correct stage order
- [ ] Frameworks selected based on case type
- [ ] Explicit degraded mode notice included
- [ ] Analysis uses cached knowledge from SECOND-KNOWLEDGE-BRAIN
- [ ] All quality gates pass (with adapted citations)
- [ ] Recommendations are still actionable
- [ ] Limitations clearly stated

### Expected Output Snippet
```markdown
## Degraded Mode Notice

**⚠️ Operating in Degraded Mode**

This analysis was conducted without live internet access. The following limitations apply:
- Industry benchmarks are from cached knowledge (may not reflect latest data)
- Current market conditions and recent research are not incorporated
- Real-time pricing and logistics indices are not available

**Recommendation**: When internet access is available, run this analysis again to incorporate:
- Latest industry benchmarks from Gartner, ASCM
- Recent academic research on inventory optimization
- Current economic conditions affecting supply chain

---

## Executive Summary

**Overall Grade**: {grade} (Score: {score}/100)

**Analysis Based On**: Cached frameworks and benchmarks from SECOND-KNOWLEDGE-BRAIN

[Rest of report follows standard structure with appropriate citations]
```

---

## Scenario 6: Multi-Site Business (Complexity)

### User Input
"We have 5 warehouses across 3 regions. Inventory is distributed but we're not sure it's optimal. How should we approach this?"

### Expected Behavior
The skill should:
1. Use `sub-intake` to understand multi-site structure
2. Select appropriate frameworks (SCOR + multi-echelon inventory)
3. Address network optimization and allocation
4. Provide recommendations for multi-site coordination

### Detailed Test Steps

**Step 1: Intake Stage**
- **Expected Questions**:
  - How are the 5 warehouses distributed? (regions, proximity to customers)
  - Is demand regional or national?
  - What is the current inventory allocation strategy?
  - How are replenishment decisions made? (centralized vs. decentralized)
  - What are the inter-warehouse transfer costs and lead times?
  - Are there any items that must be stocked at all locations?

**Step 2: Framework Selection**
- **Expected Frameworks**:
  - Primary: SCOR model (Plan-Source-Make-Deliver-Return)
  - Secondary: Multi-echelon inventory optimization
  - Justification: Multi-site requires network-level optimization

**Step 3: Research Stage**
- **Expected Sources**:
  - Multi-echelon inventory research
  - Network optimization best practices
  - Industry case studies on distribution network design

**Step 4: Scoring Stage**
- **Expected Dimension Scores**:
  - Inventory Efficiency: Likely medium (opportunity in network optimization)
  - Flow Efficiency: Variable (depends on network design)
  - Resilience: Likely medium (multiple sites provide resilience)
- **Expected Evidence Citations**:
  - Multi-echelon optimization research
  - SCOR model for network assessment
  - Industry benchmarks on distribution networks

**Step 5: Challenge Stage**
- **Expected Assumption Tests**:
  - What if demand shifts between regions?
  - What if one warehouse fails?
  - What if transportation costs increase?

**Step 6: Roadmap Stage**
- **Expected Recommendations**:
  1. Aggregate network view (centralize data)
  2. Optimize inventory allocation by region
  3. Implement cross-docking or pool-of-stock where appropriate
  4. Establish inter-supply and transfer protocols
  5. Consider network optimization (consolidate/expand warehouses)

**Step 7: Synthesis Stage**
- **Expected Report Structure**:
  - Network assessment (current state)
  - Optimization opportunities
  - Prioritized roadmap for network improvements

### Pass Criteria
- [ ] Correct stage order
- [ ] Frameworks named and justified for multi-site context
- [ ] Network-level recommendations provided
- [ ] All quality gates pass
- [ ] Recommendations are specific to multi-site situation

---

## Scenario 7: Seasonal Demand (Forecasting Challenge)

### User Input
"Our demand is highly seasonal. We struggle with stockouts in peak season and excess stock in off-season. How do we handle this?"

### Expected Behavior
The skill should:
1. Use `sub-intake` to understand seasonality pattern
2. Select appropriate frameworks (forecasting + dynamic safety stock)
3. Address seasonality-specific challenges
4. Provide recommendations for seasonal optimization

### Detailed Test Steps

**Step 1: Intake Stage**
- **Expected Questions**:
  - What is the seasonal pattern? (months, amplitude)
  - How many seasons per year? (1 peak, 2 peaks, continuous)
  - How far in advance can you predict the peak?
  - What is current forecast accuracy during peak vs. off-peak?
  - How do you currently handle the transition between seasons?

**Step 2: Framework Selection**
- **Expected Frameworks**:
  - Primary: Seasonal forecasting (Holt-Winters) + dynamic safety stock
  - Secondary: Service level modeling (peak vs. off-peak targets)
  - Justification: Seasonality requires time-aware forecasting and policies

**Step 3: Research Stage**
- **Expected Sources**:
  - Seasonal forecasting research
  - Dynamic safety stock models
  - Industry case studies on seasonal inventory management

**Step 4: Scoring Stage**
- **Expected Dimension Scores**:
  - Forecast Quality: Likely low (seasonal mismatch)
  - Service Level: Likely low in peak, high in off-peak (inconsistent)
  - Inventory Efficiency: Likely medium (excess in off-peak)
- **Expected Evidence Citations**:
  - Seasonal forecasting methods (Holt-Winters)
  - Dynamic safety stock research
  - Service level optimization for seasonal demand

**Step 5: Challenge Stage**
- **Expected Assumption Tests**:
  - What if peak demand is higher than forecast?
  - What if season shifts earlier or later?
  - What if forecast error is larger than assumed?

**Step 6: Roadmap Stage**
- **Expected Recommendations**:
  1. Implement seasonal forecasting (Holt-Winters or similar)
  2. Apply dynamic safety stock (vary by season)
  3. Use service level differentiation (higher in peak, lower in off-peak)
  4. Consider capacity or supplier flexibility for peak
  5. Phase inventory build-up before peak (ramp-down after peak)

**Step 7: Synthesis Stage**
- **Expected Report Structure**:
  - Seasonal demand pattern analysis
  - Forecasting and policy recommendations
  - Implementation timeline aligned with seasonal cycle

### Pass Criteria
- [ ] Correct stage order
- [ ] Frameworks named for seasonality
- [ ] Seasonal-specific recommendations provided
- [ ] All quality gates pass
- [ ] Recommendations are actionable for seasonal business

---

## Regression Test Protocol

### Adding Real User Runs as Regression Cases

After each real user interaction, add to this section:

#### Regression Case {N}: [Date] - [Brief Description]

**User Input**: [verbatim user request]

**Key Outputs**:
- Case type identified: [type]
- Frameworks selected: [list]
- Overall grade: [grade/score]
- Top 3 recommendations: [list]

**Validation**:
- [ ] Stages executed in correct order
- [ ] All quality gates passed
- [ ] User feedback: [positive | negative | neutral]
- [ ] Adjustments needed: [if any]

**Notes**: [any unusual aspects, edge cases, or learnings]

---

## Test Execution Checklist

### Pre-Test Setup
- [ ] All sub-skills are present and readable
- [ ] SECOND-KNOWLEDGE-BRAIN.md is populated
- [ ] Test harness or manual invocation ready

### Scenario Execution
For each scenario:
- [ ] Execute skill with scenario input
- [ ] Verify stage order
- [ ] Check framework selection
- [ ] Validate evidence citations
- [ ] Confirm roadmap prioritization
- [ ] Ensure quality gates pass
- [ ] Verify output format

### Post-Test Documentation
- [ ] Record results in regression section
- [ ] Document any failures or issues
- [ ] Update test scenarios if needed
- [ ] Verify `knowledge_updater.py` can still run

---

## Expected Test Environment

### Required Files
- `skills/main.md` (harness)
- `skills/sub-intake.md`
- `skills/sub-framework-selector.md`
- `skills/sub-scoring-engine.md`
- `skills/sub-improvement-roadmap.md`
- `SECOND-KNOWLEDGE-BRAIN.md`
- `tools/knowledge_updater.py`
- `tests/test-scenarios.md` (this file)

### Optional (for full testing)
- Internet access (for live research scenarios)
- crawl4ai installation (for knowledge updater testing)

---

## Continuous Improvement

**Test Maintenance**:
- Review and update scenarios quarterly
- Add regression cases from real user runs
- Update expected outputs as frameworks evolve
- Keep benchmarks current with industry changes

**Coverage Goals**:
- All 5 standard scenarios tested monthly
- Regression cases tested after each skill update
- Edge cases explored quarterly
- Performance benchmarked (response time, quality)

---

*Last updated: 2026-07-02*
*Scenarios validated against harness version 1.0*
