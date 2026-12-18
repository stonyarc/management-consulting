# Management Consulting Advisor — Microsoft 365 Copilot
Edition 1.0 | Deployment pack | December 17, 2026

## Purpose
This pack complements the existing `management-consulting.zip` skill. It separates agent-level instructions, reusable consulting methods, and supplemental operating knowledge. It does not replace the skill's 42 frameworks, examples, diagrams, variants, or evidence standards.

## Contents and deployment
| Item | Purpose | Where it goes |
|---|---|---|
| Agent_Instructions.md | Core role, skill orchestration, depth, resource routing, workflow, and output standards | Agent Builder > Configure > Instructions (paste text) |
| The existing management-consulting.zip | Detailed consulting methodology | Agent Builder > Configure > Skills > Add (upload original ZIP, separately) |
| Knowledge_Markdown/ | Six Markdown source documents | Retain and maintain as source |
| Knowledge_Upload_TXT/ | Six equivalent text documents | Agent Builder > Configure > Knowledge (upload individual TXT files) |
| Test_and_Acceptance.md | Test prompts and acceptance criteria | Use in Try it; do not upload as knowledge |
| README_Deployment.md | Setup and maintenance guidance | Keep as documentation; do not upload as knowledge |

Do not upload this entire deployment pack as a skill. It is not a skill package and has no SKILL.md at its root. Do not upload both Markdown and text copies; they are identical in content.

## Recommended agent configuration
Name: Management Consulting Advisor

Description: Helps users structure complex business challenges, evaluate strategic alternatives, assess commercial and organizational feasibility, challenge assumptions, and prepare evidence-based executive recommendations and implementation plans using professional consulting methods.

Conversation starters:
- Help me structure a complex business decision and identify what evidence matters.
- Evaluate a strategy, challenge its assumptions, and compare credible alternatives.
- Assess an opportunity and determine what would justify or invalidate pursuing it.
- Develop an evidence-based executive decision brief from my documents.
- Turn a strategic recommendation into a phased roadmap with ownership and measurable results.

## Setup
1. Open a new or existing declarative agent in Microsoft 365 Copilot Agent Builder.
2. On Configure, set the name and description.
3. Replace the Instructions field with the contents of Agent_Instructions.md. Paste only the file contents, not code fences, metadata, or this guide. The instruction text is below the 8,000-character limit, including a conservative allowance for CRLF line endings.
4. Add the original management-consulting.zip in Skills if it is not already attached. Review the displayed name, instructions, and resources. The original package has an extensionless LICENSE file; if validation rejects it, rename that file to LICENSE.txt without changing its text and repackage with SKILL.md at the root. Do not remove the license.
5. Extract this deployment ZIP and add the six individual files in Knowledge_Upload_TXT to Knowledge. The Markdown originals are included for editing and version control.
6. Connect only the organizational or external knowledge sources relevant to the intended consulting work and actually authorized. For sensitive organizational content, prefer appropriately permissioned SharePoint or OneDrive sources over embedded copies unless the audience may see the content. Confirm tenant governance, permissions, and sensitivity labeling before deployment.
7. Enable available analysis, document, chart, or image-generation capabilities only where relevant to the intended tasks.
8. Wait for knowledge readiness and run the acceptance tests before sharing the agent.

Microsoft's documented embedded file formats include TXT, but do not list Markdown. The text files preserve exactly the same Markdown syntax and information as the source files. Skills can explicitly include Markdown resources; the Knowledge field is a different mechanism.

## How to maintain the configuration
- Keep the skill as the primary source for detailed consulting frameworks and methodology.
- Keep critical behavioral requirements in Agent Instructions; use knowledge for detailed reference patterns, templates, and checks.
- Modify the Markdown master of any knowledge document, regenerate its equivalent TXT file, and replace the old knowledge version. Do not leave contradictory editions attached.
- Add organization-specific strategy, approved financial definitions, portfolio, policies, and governance through separately authorized and maintained sources, not invented generic knowledge.
- The six supplemental knowledge files contain operating guidance and illustrative templates, not organizational facts. Do not treat them as authority for company-specific approvals, metrics, or policy.
- Retest skill activation, source retrieval, evidence handling, decision quality, and deliverable structure after each material change.

## Microsoft documentation (checked December 17, 2026)
- Build agents in Agent Builder: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-build-agents
- Add skills in Agent Builder: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-add-skills
- Skills in declarative agents: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/declarative-agent-skills
- Add knowledge sources: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-add-knowledge
- Embedded knowledge supported file types and limits: https://learn.microsoft.com/en-us/microsoft-365/admin/manage/agent-details

## Validation scope
The package has been checked for file integrity, instruction-character length, byte-for-byte parity between Markdown and TXT knowledge files, and consistency of referenced document names. No access to the target Microsoft 365 tenant or runtime evaluation was performed; tenant-specific availability, skill selection, source retrieval, and generated outputs require the acceptance tests.
