---
title: "Accessible workspaces"
version: "1.3.0"
updated: "2027-01-01"
owner: "Double FW Ltd"
license: "MIT"
language: "en-GB"
status: "editorial_guidance_for_local_adoption"
---

# Accessible Workspaces

A practical design and operations resource for offices, production workrooms and shared workplaces. Review the connected journey: understanding the site, arrival, routes, necessary work, meetings and welfare facilities, support and safe departure. This supports workplace design/facilities teams, employers, access professionals, affected workers and AI-assisted drafting/review.

## Start here

1. Read the [Inclusive Workplace Design guide](Inclusive_Workplace_Design_Guide.md) for the rationale, design approaches, examples, responsibilities and evaluation methods. Use the [21-item checklist](Accessible_Workspaces_Design_Checklist.md) as the canonical AW register.
2. Identify the actual project, jurisdiction, building use, work tasks, stage and operating conditions.
3. Use [review and handover guidance](Workspace_Review_and_Handover.md) to establish relevant roles, safe participation, interim access and verification. A manager coordinating support is not automatically the owner controlling a route or system.
4. Record evidence and its limitations using the five review statuses and separate check results. The [record guide](Workspace_Review_and_Handover.md#record-progress-and-evidence-separately) explains the distinctions.
5. If structured records are useful, use the [JSON Schema](workspace-finding.schema.json) and [blank illustrative example](workspace-finding.example.json). Null means unassigned, not approved or complete. Completed sensitive records belong outside this public repository.
6. For AI assistance, read [AGENTS.md](AGENTS.md) and [terminology alignment](Terminology_Alignment.md). Revisit affected tasks after changes, reported barriers or implementation.

## Repository contents

| Resource | Purpose and status |
| --- | --- |
| [Accessible Workspaces Design Checklist](Accessible_Workspaces_Design_Checklist.md) | AW-01–AW-21 across orientation, routes, work/facilities, support and emergency/review considerations. |
| [Inclusive Workplace Design guide](Inclusive_Workplace_Design_Guide.md) | Explanatory guidance: 20 chapters, all 21 AW requirements, examples and evaluation methods. |
| [Requirements traceability](Inclusive_Workplace_Design_Traceability.md) | Original prompts and source mappings; repository-only reference, not separate requirements or training evidence. |
| [Editorial validation](Inclusive_Workplace_Design_Validation.md) | Historical development checks and limitations; repository-only, not a current test certificate. |
| [AGENTS.md](AGENTS.md) | Versioned agent guidance, scope/authority/privacy boundaries, evidence handling and outputs for local adoption. |
| [Review and handover guidance](Workspace_Review_and_Handover.md) | Local delivery roles, progress/results, meeting/event setups, verification and review. |
| [Finding schema](workspace-finding.schema.json) | JSON Schema Draft 2020-12 for local record structure and conditional requirements. It is not evidence or an installed validator. |
| [Blank finding example](workspace-finding.example.json) | Structurally valid illustration with unassigned values; not an actual workspace review. |
| [Terminology alignment](Terminology_Alignment.md) | Shared Double-FW meanings, source-owned identifiers and evidence distinctions. |
| [Related public guidance](Related_Double_FW_Guidance.md) | Optional public HR/lifecycle, governance, QA, cognitive UX, data ethics and document resources. |
| [NOTICE](NOTICE.md) and [LICENSE](LICENSE) | Attribution, source/evidence boundaries and sole project licence: MIT. |

## Scope, evidence and safety

These are review prompts and proposed good practice for local adoption, not an adopted employer policy, complete professional access assessment, technical specification, legal advice or approval. The England-oriented source routes do not determine every project’s jurisdiction, premises use, construction/alteration or operational obligations. Establish applicable requirements with the responsible people and appropriate current primary sources.

Keep progress, scoped check results, proposed actions and actual decisions separate. In progress means unknown for the parent item, not a partial pass. Works as intended requires actual scoped verification and does not mean universally accessible or legally compliant. Not applicable needs a rationale and an accepted applicability decision; missing evidence is not an exemption. A credible reported barrier remains evidence even without direct observation.

Use safe, proportionate walkthroughs, reports and representative work tasks; a full-shift trial is not automatically required. Do not ask someone to use an unsafe route, attempt a transfer or demonstrate an emergency failure. Dimensions, lifting/transfer equipment, tactile/acoustic/light design and fire/evacuation arrangements need relevant competent input. This checklist does not design or approve them. Keep necessary interim access while decisions are resolved.

Physical and digital dependencies both matter. A route or room review does not establish the accessibility of booking, entry or work software, and a clean digital scan does not certify a physical site. P/N/C labels are broad scanning tags, not diagnoses or a complete taxonomy. Respect individual choice, Deaf and neurodivergent identities, privacy and dignity.

## References

The following primary/practitioner routes support project-specific enquiry. Their availability/publication scope was checked selectively during the 22 November 2026 editorial revision; no full technical standards review, legal-applicability decision or site inspection is claimed. Confirm current editions, amendments, jurisdiction, premises use and actual requirements before a live decision.

- [Approved Document M](https://www.gov.uk/government/publications/access-to-and-use-of-buildings-approved-document-m): use the relevant volume and amendments; Volume 2 concerns buildings other than dwellings in its stated scope.
- [HSE disabled workers and employer duties](https://www.hse.gov.uk/disability/employers-duties/index.htm), [DSE assessment](https://www.hse.gov.uk/msd/dse/assessment.htm) and [workplace facilities](https://www.hse.gov.uk/simple-health-safety/workplace-facilities/health-safety.htm).
- [Acas reasonable adjustments](https://www.acas.org.uk/reasonable-adjustments) and [neurodiversity adjustments](https://www.acas.org.uk/reasonable-adjustments/adjustments-for-neurodiversity).
- [BSI PAS 6463](https://www.bsigroup.com/en-GB/insights-and-media/insights/brochures/pas-6463-design-for-the-mind-neurodiversity-and-the-built-environment/) and [RNIB Building Sight, 2023 PDF](https://www.rnib.org.uk/documents/3205/Building_Sight_2023_lGasFEr.pdf): source publications retain their own rights; the references are not copied standards clauses or a substitute for competent design advice.
- [GOV.UK means of escape for disabled people, accessible version](https://www.gov.uk/government/publications/fire-safety-risk-assessment-means-of-escape-for-disabled-people/fire-safety-risk-assessment-means-of-escape-for-disabled-people-accessible-version): check scope and actual fire-safety arrangements with the responsible competent roles.

Use [related public Double-FW guidance](Related_Double_FW_Guidance.md) for broader employee lifecycle and organisational support. This checklist does not cover every recruitment, career, retention or event-organising task. Local responsibility and meeting guidance is available here without private repository dependencies.

## Agent, retrieval and training use

Retain whole AW prompts, context, evidence/authority limits, source revision and item IDs. Do not silently truncate a multi-part item or mistake the schema/example for completed employee evidence. The [Hugging Face dataset](https://huggingface.co/datasets/GarethFW/Accessible_Workspace_Design) is produced by the [weekly sync workflow](.github/workflows/huggingface-sync.yml), once its token is configured and the first run succeeds. It includes eight maintained Markdown guidance files, including the new guide, the complete JSON Schema, the blank example and the unchanged MIT licence. The traceability and historical validation documents remain on GitHub only; they are not exported as training records. Related public repository links remain in the source text; linked source bodies are not automatically imported.

The dataset provides complete documents, 21 AW checklist prompts as an overlapping retrieval view, and separately labelled record resources. The guide elaborates the same prompts; do not count guide, checklist or retrieval views as independent evidence. Retrieve the checklist for exact identifiers and wording, the guide for explanations, and the handover/schema for evidence workflows. The blank example remains illustrative and unassessed. Source revisions and hashes accompany records. This does not install a model, retrieval service or operational validation service. See [setup and coverage](huggingface/SETUP.md) and the [explicit source inventory](huggingface/export-config.json). New substantive committed files, including nested files, stop export until explicitly classified; reserved implementation directories and the two explicit repository-only editorial references are excluded.

Keep personal, health, adjustment, identifying case information, credentials and confidential site/security details out of public content and datasets. Use actual approved restricted record arrangements; none is configured by this repository. A schema cannot verify that free text is non-identifying or that evidence/authority is genuine.

## Maintenance and licence

The [guidance validation workflow](.github/workflows/validate-workspace-guidance.yml) runs source checks, regression tests and a local export preview on pull requests and pushes to main, without publishing or requiring a Hugging Face token.

Preserve AW-01–AW-21 and keep the checklist, explanatory guide, traceability, agent guidance, schema, example, README and references consistent. Historical validation retains its original scope; do not present it as a live test result. Version changes, editorial checks, actual inspections and approvals are distinct; a merge or export does not renew evidence or adopt policy. MIT, copyright 2026 Double FW Ltd. See [LICENSE](LICENSE) and [NOTICE](NOTICE.md); external works retain their rights.

## About the author

Gareth Ford Williams is a senior leader in accessibility and inclusive design and co-founder of Double FW Ltd. His work spans accessibility, UX, technical standards, assistive technology and inclusive media. At the BBC, he led accessibility and UX work and chaired standards governance, translating research and policy into practical guidance.

## About Double FW Ltd

Double FW Ltd is a UK accessibility and inclusive design consultancy. It helps organisations build accessibility into strategy, governance, brands, products, content and services. Its public repositories provide practical guidance for people and AI-assisted workflows.
