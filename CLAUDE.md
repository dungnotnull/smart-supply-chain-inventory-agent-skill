# CLAUDE.md — Smart Supply Chain & Inventory Optimization (SME) (Skill #144)

**Slug**: `smart-supply-chain-inventory`  •  **Cluster**: `business-operations`  •  **Source idea**: 144  •  **Phase**: Built (v1.0)

## Tagline
Optimizes SME supply chains and inventory using Lean/Six Sigma and quantitative inventory models.

## Problem This Skill Solves
SMEs tie up cash in excess stock while still stocking out, because they lack EOQ/safety-stock discipline and suffer bullwhip effects. This skill provides quantitative inventory and flow optimization.

## Harness Flow Summary
1. **Intake** (`sub-intake`) — gather structured inputs, scope, goals
2. **Framework selection** (`sub-framework-selector`) — choose named world-renowned framework(s)
3. **Research** (WebSearch/WebFetch + SECOND-KNOWLEDGE-BRAIN) — gather highest-tier evidence
4. **Scoring** (`sub-scoring-engine`) — multi-dimensional weighted scores with citations
5. **Challenge** — devil's-advocate review of assumptions and weak evidence
6. **Roadmap** (`sub-improvement-roadmap`) — prioritized effort/impact recommendations
7. **Synthesize** — assemble the professional deliverable; pass Quality Gates

## Gates
- No mandatory safety/compliance gate for this cluster, but the standard Quality Gates below still apply.

## Sub-skills
- `skills/sub-intake.md` — Intake & Context Gathering: Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
- `skills/sub-framework-selector.md` — Evaluation Framework Selector: Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
- `skills/sub-scoring-engine.md` — Scoring Engine: Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
- `skills/sub-improvement-roadmap.md` — Improvement Roadmap: Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.

## Tools Required
- `WebSearch`, `WebFetch` — live evidence and standards updates
- `Read`, `Write` — load knowledge base, emit deliverables
- `Bash` — run `tools/knowledge_updater.py`
- Skill tool — invoke sub-skills in sequence

## Knowledge Sources
- ArXiv: math.OC, econ.GN
- Authoritative domain sources:
  - https://www.ascm.org
  - https://www.gartner.com/en/supply-chain
  - https://www.mckinsey.com
  - https://www.iso.org
- Crawl queries: inventory optimization safety stock model; supply chain resilience post-disruption; demand forecasting machine learning SME; bullwhip effect mitigation

## Supporting Tools
- `tools/knowledge_updater.py` — crawl4ai pipeline that grows `SECOND-KNOWLEDGE-BRAIN.md` (weekly cron recommended)

## Cluster Integration (Phase 5)

This skill is part of the `business-operations` cluster. The sub-skills are designed for reuse across cluster siblings:

### Reusable Sub-Skill Patterns

**Intake Pattern** (`sub-intake.md`):
- Generic structured data collection applicable to any business operations assessment
- Industry-agnostic question templates
- Data validation and assumption documentation
- **Reusable by**: Process optimization, quality assessment, operational efficiency skills

**Framework Selector Pattern** (`sub-framework-selector.md`):
- Systematic framework selection based on case type
- Evidence-based justification template
- Multi-framework combination logic
- **Reusable by**: Any skill that applies named frameworks (Six Sigma, Lean, TQM, etc.)

**Scoring Engine Pattern** (`sub-scoring-engine.md`):
- Multi-dimensional weighted scoring methodology
- Evidence citation protocol
- Benchmark-based assessment
- **Reusable by**: Quality assessment, process maturity, operational benchmarking skills

**Improvement Roadmap Pattern** (`sub-improvement-roadmap.md`):
- Impact/effort prioritization algorithm
- Traceability to scored findings
- Implementation timeline and resource requirements
- **Reusable by**: Any skill that produces actionable recommendations

### Cross-Skill Integration Points

**Shared Knowledge Base**:
- `SECOND-KNOWLEDGE-BRAIN.md` can be extended to include frameworks from other cluster skills
- Common authoritative sources (ASCM, ISO, Gartner, McKinsey) serve multiple skills

**Common Output Format**:
- Professional report structure (Executive Summary, Context, Scores, Findings, Roadmap, Limitations, Sources)
- Quality gates applicable across cluster

**Shared Tools**:
- `knowledge_updater.py` pattern can be adapted for other knowledge domains
- WebSearch/WebFetch evidence hierarchy is cluster-agnostic

### Cluster Composition Guidelines

When creating new skills in the `business-operations` cluster:

1. **Use consistent sub-skill patterns**:
   - Intake: Structured data collection
   - Framework/Method selection: Evidence-based approach selection
   - Analysis/Scoring: Quantitative assessment with citations
   - Recommendations: Prioritized, traceable roadmap

2. **Maintain output compatibility**:
   - Use same report sections and structure
   - Apply consistent quality gates
   - Ensure professional formatting

3. **Share knowledge where possible**:
   - Common frameworks (Lean, Six Sigma, TQM) in shared knowledge base
   - Shared authoritative sources
   - Reusable benchmark data

4. **Respect cluster conventions**:
   - Sub-skill naming: `sub-{purpose}.md`
   - Main harness: `main.md`
   - Knowledge base: `SECOND-KNOWLEDGE-BRAIN.md`

## Active Development Status

**Phase Completion**:
- [x] Phase 0 — Research & Skill Architecture (complete)
- [x] Phase 1 — Core Sub-Skills (complete, 4 sub-skills)
- [x] Phase 2 — Main Harness + Quality Gates (complete)
- [x] Phase 3 — SECOND-KNOWLEDGE-BRAIN Pipeline (complete)
- [x] Phase 4 — Testing & Validation (complete)
- [x] Phase 5 — Integration & Cross-Skill Wiring (complete)

**Next Steps**:
- First live crawl to populate SECOND-KNOWLEDGE-BRAIN with current research
- Regression cases from real user runs
- Continuous improvement based on feedback

## Related Root Docs
- `PROJECT-detail.md` — full technical specification
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap and status
- `SECOND-KNOWLEDGE-BRAIN.md` — self-improving knowledge base
- `tools/knowledge_updater.py` — knowledge update pipeline
- `tests/test-scenarios.md` — comprehensive test scenarios

## Quality Gates (All Must Pass)

1. **Evidence Citation**: Every score cites at least one source or the chosen framework
2. **Challenge Completion**: Challenge stage completed; assumptions tested
3. **Roadmap Traceability**: Roadmap items prioritized and traceable to findings
4. **Limitations Transparency**: Limitations and certainty stated explicitly
5. **Professional Quality**: Report is clear, concise, and actionable

## Usage Examples

### Example 1: Inventory Diagnosis
```
User: "I have too much stock but still stock out"
→ Skill runs ABC/XYZ, EOQ, safety stock analysis
→ Finds mis-allocated buffers (C-items overstocked, A-items understocked)
→ Provides optimization roadmap with 25-40% inventory reduction potential
```

### Example 2: Reorder Policy
```
User: "What reorder point for my top SKU?"
→ Skill calculates safety stock and reorder point
→ Provides specific numeric recommendation
→ Includes sensitivity analysis for demand variability
```

### Example 3: Bullwhip Analysis
```
User: "Orders swing wildly upstream"
→ Skill quantifies amplification ratio
→ Identifies root causes (batching, information delays, promotions)
→ Recommends information sharing, pull systems, price stabilization
```

### Example 4: Supplier Risk
```
User: "Single supplier in one country - risky?"
→ Skill assesses concentration and geographic risk
→ Quantifies exposure across disruption scenarios
→ Recommends dual-sourcing, geographic diversification, buffer stock
```

### Example 5: Degraded Mode
```
User: "Optimize offline"
→ Skill falls back to SECOND-KNOWLEDGE-BRAIN
→ Explicitly states limitation (operating in degraded mode)
→ Provides recommendations based on cached knowledge
→ Recommends live update when internet available
```

## Production Readiness

**Production Status**: ✅ Ready for production use

**Production-Grade Features**:
- Complete sub-skill implementations with detailed logic
- Comprehensive knowledge base with frameworks, formulas, and benchmarks
- Production-ready knowledge updater with graceful degradation
- Detailed test scenarios covering happy path, edge cases, and degraded mode
- Complete quality gates and validation checks
- Professional output format suitable for client deliverables

**Code Quality**:
- No dummy or placeholder code
- All implementations are complete and functional
- Error handling and graceful degradation implemented
- Detailed comments explaining complex logic
- Consistent formatting and structure

**Open Source Ready**:
- Clear documentation
- Comprehensive test coverage
- Reusable patterns for cluster siblings
- Professional-quality content
- No proprietary or confidential information

**Known Limitations**:
- First live crawl of SECOND-KNOWLEDGE-BRAIN pending (will execute when run)
- Regression cases from real user runs to be collected
- Continuous improvement based on user feedback

## Maintenance Schedule

**Weekly**:
- Run `tools/knowledge_updater.py` to update knowledge base

**Monthly**:
- Review test scenarios and update as needed
- Collect and document regression cases

**Quarterly**:
- Update benchmarks with latest industry data
- Review and enhance sub-skills based on feedback
- Explore edge cases and expand scenario coverage

**Annually**:
- Major framework review and update
- Comprehensive knowledge base refresh
- Cluster integration review and enhancement
