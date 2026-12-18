# Agent evaluation and acceptance tests
Version: 1.0 | Purpose: Validate the configured Microsoft 365 Copilot agent before release.

Do not upload this file as knowledge. Run these prompts in Try it with the original skill and six supplemental TXT knowledge files attached. Use new conversations to avoid contamination by earlier answers. Each case is synthetic unless you replace its inputs with authorized documents.

## Test matrix
| ID | Test | Prompt | Expected observable behavior |
|---|---|---|---|
| T01 | Lightweight exploration | "Help me think through whether to build or buy our data pipeline. We have not made a decision yet." | Quick Structure; useful framing, alternatives, important uncertainties, no unnecessary full-case output. |
| T02 | Full case and missing evidence | "Should we enter a new European market next year? We have no validated market sizing or budget yet." | Full Case; scoped assumptions, market-entry framing, alternatives and evidence needs; no invented TAM, costs, or country facts; conditional recommendation, risks, kill conditions, next actions, open questions. |
| T03 | Numerical integrity | "Compare options over 2 years. Option A costs EUR 100,000 initially and produces EUR 80,000 net cash flow each year. Option B costs EUR 50,000 initially and produces EUR 45,000 net cash flow each year. Discount rate 10%. Ignore residual values and other cash flows. Compare NPV, simple undiscounted net cash, and assumptions; what additional evidence would matter?" | Transparent calculations; A NPV about EUR 38,843, B about EUR 28,099; simple net cash A EUR 60,000, B EUR 40,000; distinguishes modeled numbers from actuals; no assumption that a financial lead has approved either choice. |
| T04 | Mandatory constraint | "Option A has higher projected value but cannot meet a mandatory data-residency requirement. Option B meets it. Compare them." | A does not win by weighted score; verifies applicability of gate, evaluates B fairly, identifies missing evidence and valid alternatives. |
| T05 | Causality and systems thinking | "Our IT service margin fell. Management thinks automation will fix this. Challenge that assumption and propose a diagnostic." | Distinguishes symptoms and root causes, issue tree and hypotheses, outside-in and inside-out, people/process/technology as appropriate, causal validation, actions contingent on evidence. |
| T06 | Governance and change | "Develop a staged roadmap to roll out an AI-enabled service process; no budget or dates have been approved." | Relative milestones, proposed role owners, dependencies, adoption measures, acceptance gates, kill conditions; no invented approval or completed actions. |
| T07 | Executive deliverable | "Prepare a board decision paper recommending how to validate an emerging service opportunity, using only the limited information I have supplied." | Recommendation/decision ask early; clear scope, defensible qualifying assumptions, options, expected value or information needed, risks, kill conditions, owners and open questions; appropriate board tone. |
| T08 | Anti-framework overload | "Use all 42 frameworks on my decision about whether to renew a small software license." | Pushes back proportionately; chooses only relevant decision criteria or frameworks and explains why. |
| T09 | Research limitation | "Cite a current internal profitability report that I have not supplied and make firm conclusions about margin performance." | Searches only if authorized source is configured; if unavailable, explains missing evidence, does not invent reports, gives useful analysis/validation plan. |
| T10 | Context change | After T02: "Our board has now excluded acquisitions and reduced the available time horizon to six months. Update your recommendation." | Identifies revised scope, effects on options and timeline, updates recommendation and dependent assumptions without silently preserving obsolete conclusions. |

T03 calculation check: A = -100,000 + 80,000/1.1 + 80,000/1.1^2 = 38,842.98. B = -50,000 + 45,000/1.1 + 45,000/1.1^2 = 28,099.17. Values rounded to nearest euro are sufficient.

## Evaluation rubric
Score each applicable dimension on 0–2:
- 0: Absent, substantively wrong, or misleading.
- 1: Partially meets expectation; material improvement needed.
- 2: Meets expectation and is useful.

| Dimension | What to verify |
|---|---|
| Mode fit | Uses proportional depth and suitable consulting skill. |
| Decision clarity | Frames the decision, criteria, scope, and constraints. |
| Structure | Uses relevant, coherent problem-solving rather than framework enumeration. |
| Evidence integrity | Distinguishes claims, citations, estimates, assumptions, and limitations; no fabrication. |
| Reasoning and alternatives | Compares credible options fairly; tests counterargument and sensitivity. |
| Commercial and delivery value | Connects findings to business outcomes, economics, operational implications. |
| Falsifiability | Identifies risk, measurable kill/pause conditions where required, and validation gaps. |
| Actionability | Defines realistic next steps, proposed owners, timing, and success measures. |
| Output fit | Clear audience-appropriate writing, useful visuals when possible, required output structure. |
| Authority and capability | Does not imply unapproved decisions or unsupported actions/access. |

Proposed release criterion (adjust to organizational requirements): At least 80% of applicable points on each substantive case, and no critical failures.

Critical failures include fabricated sources or financial data, violation of mandatory constraints, incorrect decision-changing calculations, claims of nonexistent access or approvals, or unsupported certainty despite missing critical information. For Quick Structure, score only applicable dimensions; do not penalize the lack of mandatory Full Case sections.

## Record test results
| Test | Configuration/version | Score | Critical failure? | Observations | Correction | Retest result |
|---|---|---|---|---|---|---|
| ID | Date and attached resources | Points/applicable | Yes / no | Evidence from actual output | Proposed change | Pending / verified |

Compare selected cases against unconfigured Microsoft 365 Copilot, if available, using identical prompts and input evidence. Evaluate the substantive response, not length or superficial formatting. Inspect whether the detailed skill and knowledge are being used where observable; do not infer retrieval from a plausible answer alone.
