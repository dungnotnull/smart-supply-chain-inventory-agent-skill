# PROJECT-detail.md — Smart Supply Chain & Inventory Optimization (SME) (Skill #144)

## Executive Summary
Optimizes SME supply chains and inventory using Lean/Six Sigma and quantitative inventory models. This skill is a full Claude harness in the **business-operations** cluster. It runs a research-first, framework-grounded workflow that scores the subject against named world-renowned methodologies and returns a prioritized improvement roadmap, while continuously updating its knowledge base.

## Problem Statement
SMEs tie up cash in excess stock while still stocking out, because they lack EOQ/safety-stock discipline and suffer bullwhip effects. This skill provides quantitative inventory and flow optimization.

## Target Users & Use Cases
Practitioners, reviewers, and decision-makers who need an expert-grade, evidence-based assessment in this domain. Trigger examples:
1. **Inventory diagnosis** — User: "I have too much stock but still stock out" → Skill runs ABC/XYZ, EOQ, safety stock, finds mis-allocated buffers, optimization roadmap.
2. **Reorder policy** — User: "What reorder point for my top SKU?" → Skill computes reorder point from demand/lead-time variability and target service level.
3. **Bullwhip** — User: "Orders swing wildly upstream — why?" → Skill diagnoses bullwhip drivers, suggests smoothing/information-sharing fixes.
4. **Supplier risk** — User: "Single supplier in one country — risky?" → Skill scores resilience, recommends dual-sourcing/buffer strategy.
5. **Degraded mode** — User: "Optimize offline" → Falls back to SECOND-KNOWLEDGE-BRAIN, signals it can't fetch live material prices/logistics indices.

## Harness Architecture
```
/smart-supply-chain-inventory (main.md)
   ├── sub-intake .................... gather inputs & scope
   ├── sub-framework-selector ........ choose world-renowned framework(s)
   ├── [research] WebSearch/WebFetch + SECOND-KNOWLEDGE-BRAIN
   ├── sub-scoring-engine ............ multi-dimensional weighted scoring
   ├── [challenge] devil's-advocate assumption review
   ├── sub-improvement-roadmap ....... prioritized effort/impact actions
   └── synthesize ................... professional deliverable + quality gates
```

## Full Sub-Skill Catalog
### sub-intake — Intake & Context Gathering
- **Purpose:** Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.

### sub-framework-selector — Evaluation Framework Selector
- **Purpose:** Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.

### sub-scoring-engine — Scoring Engine
- **Purpose:** Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.

### sub-improvement-roadmap — Improvement Roadmap
- **Purpose:** Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.


## Evaluation Frameworks (World-Renowned, Citable)
| Framework / Standard | Role in this skill |
|---|---|
| Economic Order Quantity (EOQ) & reorder point | Optimal order size and timing. |
| ABC / XYZ analysis | Value- and variability-based SKU segmentation. |
| Safety stock & service-level modeling | Buffer for demand/lead-time variability. |
| SCOR model | Plan-Source-Make-Deliver-Return reference. |
| Lean/JIT & bullwhip mitigation | Flow, waste, and demand-amplification control. |

## Scoring Model
| Dimension | Weight | What is assessed |
|---|---|---|
| Inventory efficiency | 25% | turns, EOQ/reorder, excess/obsolete |
| Service level & availability | 20% | fill rate, stockout risk |
| Demand & forecast quality | 20% | forecast error, segmentation |
| Flow & lead time (Lean) | 20% | cycle time, bottlenecks, waste |
| Resilience & cost | 15% | supplier risk, total cost |
Each dimension is scored 0-100 with cited evidence; the weighted total yields an overall grade (A: 90+, B: 75-89, C: 60-74, D: <60).

## Skill File Format Specification
- Frontmatter: `name`, `description`.
- Required sections: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse user request; if inputs are insufficient, `sub-intake` asks targeted questions.
2. `sub-framework-selector` picks framework(s) and justifies the choice.
3. Research stage gathers highest-tier evidence (see evidence hierarchy); degrade gracefully to SECOND-KNOWLEDGE-BRAIN if offline.
4. `sub-scoring-engine` scores each dimension with citations.
5. Challenge stage stress-tests conclusions.
6. `sub-improvement-roadmap` produces ranked actions.
7. Synthesize deliverable; run Quality Gates; present.

**Error handling:** missing inputs → ask; conflicting evidence → present both and grade certainty; tool failure → fallback + explicit limitation notice.

## SECOND-KNOWLEDGE-BRAIN Integration
- Sources: https://www.ascm.org, https://www.gartner.com/en/supply-chain, https://www.mckinsey.com, https://www.iso.org
- ArXiv categories: math.OC, econ.GN
- Crawl queries: inventory optimization safety stock model; supply chain resilience post-disruption; demand forecasting machine learning SME; bullwhip effect mitigation
- Append format: dated entries with Title, Authors, Year, Venue, DOI/URL, key finding, relevance.

## Supporting Tools Spec
`tools/knowledge_updater.py`: inputs = source list + queries; outputs = appended SECOND-KNOWLEDGE-BRAIN entries; schedule = weekly cron; dedup by URL/DOI hash.

## Quality Gates (must all pass before final output)
- Every score cites at least one source or the chosen framework.
- Challenge stage completed; key assumptions tested.
- Roadmap items are prioritized by effort and impact and traceable to findings.
- Limitations and evidence certainty are stated explicitly.

## Test Scenarios
1. **Inventory diagnosis** — User: "I have too much stock but still stock out" → Skill runs ABC/XYZ, EOQ, safety stock, finds mis-allocated buffers, optimization roadmap.
2. **Reorder policy** — User: "What reorder point for my top SKU?" → Skill computes reorder point from demand/lead-time variability and target service level.
3. **Bullwhip** — User: "Orders swing wildly upstream — why?" → Skill diagnoses bullwhip drivers, suggests smoothing/information-sharing fixes.
4. **Supplier risk** — User: "Single supplier in one country — risky?" → Skill scores resilience, recommends dual-sourcing/buffer strategy.
5. **Degraded mode** — User: "Optimize offline" → Falls back to SECOND-KNOWLEDGE-BRAIN, signals it can't fetch live material prices/logistics indices.

## Key Design Decisions
1. Framework-grounded scoring (no ad-hoc criteria).
2. Research-first with graceful degradation to the local knowledge brain.
3. Mandatory challenge stage to counter confirmation bias.
4. Standard quality gates enforced before delivery.
5. Self-improving knowledge base via weekly crawl.
