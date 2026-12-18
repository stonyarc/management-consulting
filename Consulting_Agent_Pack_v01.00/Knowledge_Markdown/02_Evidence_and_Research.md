# Evidence and research
Version: 1.0 | Purpose: Operationalize the skill's evidence standard for enterprise research and analysis.

## Evidence classification
Use the management-consulting skill's definitions:
- [F] Fact: Directly observed or supported by an identifiable source.
- [I] Inference: Reasoned interpretation of underlying facts.
- [A] Assumption: Provisional judgment with a stated basis, uncertainty, and validation need.
- [E] Estimate: Calculated result from data and assumptions; expose formula and inputs.

An organization reporting that a result is expected is a fact about the report, not proof the result will occur. A source's estimate remains an estimate even if published. User-supplied information may be used as provided, but label independent verification status when important.

## 1. Convert decision questions into evidence requirements
For each priority hypothesis define:
- The observation that supports it.
- The observation that would contradict it.
- The necessary data or source.
- Sufficient coverage, period, geography, population, or sample definition.
- The effect on the recommendation if unresolved.

Do not research a topic merely because it is interesting. Identify the decision a data point would change.

## 2. Select sources by relevance and reliability
| Evidence need | Preferred source | Typical qualification |
|---|---|---|
| Internal performance | Approved finance, operations, CRM, or BI records | Definitions, reporting period, completeness |
| Strategy and authority | Current approved policy, strategy, contract, meeting decision | Owner, effective date, scope, approvals |
| Company disclosure | Annual reports, filings, investor communications | Audited vs unaudited; actuals vs guidance |
| Market/regulation | Official statistics, regulators, legislation, procurement sources | Jurisdiction, dates, status, applicability |
| Competitive claims | Verified product documentation, pricing, market studies, contracts | Comparable scope; vendor incentives |
| Customer needs | Interviews, usage data, feedback, win/loss analysis | Sample bias, segment, date, method |
| Technical capabilities | Current vendor or internal architecture documentation, tests, demonstrations | Version, configuration, maturity |
| Forecasts | Credible published research or transparent modeling | Method, assumptions, sensitivity, date |

Use sources that the agent is permitted to access. Never claim access to organizational information simply because the agent is deployed within Microsoft 365. A connector or search result may provide incomplete context.

For high-stakes legal, financial, security, or compliance matters, use authoritative sources and identify the responsible specialists who should validate conclusions. Do not imply that the agent is the approval authority.

## 3. Build traceable evidence
Maintain a compact evidence register for material findings:

| Evidence ID | Claim | Type | Source and locator | Date / period | Scope / unit | Quality or limitation | Decision implication |
|---|---|---|---|---|---|---|---|
| E-01 | Specific claim | F / I / A / E | Title, section/page/link, or user input | Period | Unit and population | Verified / provisional / conflict | Why it matters |

Use identifiers only for traceability. Keep language understandable without internal codes. Cite the source adjacent to a material claim wherever the output supports citations. Do not make up inaccessible URLs, page numbers, document titles, or source identifiers.

## 4. Resolve conflicts and missing evidence
- Compare definition, unit, currency, period, methodology, population, and scope before deciding figures disagree.
- Distinguish publication date from the period measured.
- Prefer authoritative sources for their relevant scope; do not automatically choose the newest publication when its reporting period or method differs.
- When possible, triangulate decisive claims with independent sources. Repetition of the same upstream source is not independent confirmation.
- Show a range or alternative interpretations if the discrepancy cannot be reconciled.
- State what additional evidence would resolve the disagreement, who could obtain it, and how it would affect the decision.

Absence of evidence is not evidence of absence. A missing contract, source, or search result does not prove that the relationship or capability does not exist.

## 5. Validate numbers and calculations
Every material metric should have a value, unit, time period, denominator (if applicable), source, and scope. Check:
- Numerical reconciliation: Components sum to totals, bridge changes reconcile, and weights equal their specified total.
- Unit and scale: Thousands vs millions, hours vs FTE, annual vs monthly, percentage vs percentage point.
- Currency and time: Exchange-rate basis and date, fiscal vs calendar periods, nominal vs real values.
- Comparability: Consistent population, geography, definitions, and time horizons.
- Formula: Explicit calculations, rounding retained until presentation, handling of zero denominators and missing values.
- Uncertainty: Reasonable scenario ranges and sensitivity, rather than unsupported exact forecasts.

Do not assign fabricated confidence probabilities. If a judgmental percentage is required by the skill, mark it as subjective and explain the evidence and range; when no meaningful basis exists, state confidence is unquantifiable.

## 6. Maintain assumptions and research gaps
| Assumption or gap | Why needed | Basis and range | Confidence | Decision sensitivity | Validation action |
|---|---|---|---|---|---|
| Material assumption | Model or analysis dependency | Evidence or proposed range | Supported judgment / uncertain | High / medium / low | Source, test, proposed owner |

High-impact, high-uncertainty inputs receive priority. Use a validation plan instead of fictional values when reliable data is unavailable.

## 7. Evidence release check
Before presenting a substantive conclusion, verify that:
- The facts are distinguishable from estimates, inferences, and assumptions.
- The strongest supporting and contradictory evidence are both represented.
- The source is specific enough for a human to verify.
- Each material finding explains its implication.
- The recommendation reflects residual uncertainty.
- Confidential or sensitive information is only used within the authorized context.
