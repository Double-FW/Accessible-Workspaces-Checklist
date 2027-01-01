---
title: "Inclusive Workplace Design — Editorial Validation"
version: "1.0.0"
updated: "2027-01-01"
owner: "Double FW Ltd"
license: "MIT"
language: "en-GB"
status: "editorial_guidance_for_local_adoption"
artifact_type: "repository_only_historical_editorial_validation"
source_checklist: "Accessible_Workspaces_Design_Checklist.md"
source_checklist_version: "1.2.0"
reviewed_source_commit: "9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5"
---

# Inclusive Workplace Design — Editorial Validation

**Double FW Ltd | 1 January 2027 | Editorial verification of the first guide**

## 1. Deliverables and disposition

- [Inclusive Workplace Design Guide](Inclusive_Workplace_Design_Guide.md): standalone guidance, five parts, 20 numbered chapters and 21 individual AW sections in the checklist's four original themes.
- [Requirements and source traceability](Inclusive_Workplace_Design_Traceability.md): exact source prompts with identifiers and tags; mapped guidance, responsibilities implied by design and operation, examples in the main guide, verification approach, actual regression test references, related Double-FW sources and permitted external links.
- This report records checks performed and remaining limitations. It is an editorial review, not a site audit, legal assessment, technical approval, user study or adopted policy.

**Disposition at the original editorial review:** Ready for owner editorial review and publication consideration, subject to the limitations below. No GitHub repository files or Hugging Face datasets had been changed or published at that stage. This report is retained as a historical editorial record; see the repository integration PR for subsequent implementation and test results. No consequential employment or safety decisions were made.

## 2. Source analysis and identity

The primary repository was located through the GitHub connector. Its recursive main tree listing contained 20 tracked blobs, including all seven maintained Markdown guidance documents, the schema, blank example, licence, export configuration, implementation, workflow and regression suite. All 20 files were retrieved; their local Git blob hashes were checked individually against the returned tree manifest and matched. The local source snapshot was reconstructed in an isolated Git repository to run the tests against committed bytes; its local commit is not asserted to be the upstream commit. The reviewed upstream commit is `9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5`; its actual Git tree is `f7f86d0fb40e0797aae6effae64ab004be8d8e97`. These identifiers were confirmed during repository integration. The checklist's inspected blob is `5159db500769130e10e5c7f489450e07f9964ff3`. The guide's register identifies the remaining actual blob hashes, source versions and scopes.

Source analysis used the checklist 1.2.0, review/handover 1.0.0, terminology alignment, related-source guidance, README, agent guidance, rights notice and licence, schema and illustrative example. Test and export implementation were inspected to distinguish structural and publication checks from physical workplace evaluation. The complete source prompts remained intact.

The source checklist does **not** provide separate formal item titles. To avoid fabricating canonical labels, the guide uses editorial navigation headings beside AW identifiers; it identifies the source prompt opening, source line and tags. The traceability document reproduces all 21 full source prompts exactly. The source's four thematic groups are preserved. No AW item or workplace-test identifier was invented.

One primary-source maintenance discrepancy was noted: AGENTS.md section 12 says no Hugging Face workflow or exporter is installed at that revision, whereas the current README, configuration, setup, scripts and workflow show the exporter is installed. The guide does not repeat that stale statement; it distinguishes installed export tooling from an installed workplace evidence/validation service. This discrepancy was identified at original review and is addressed by the accompanying repository integration changes.

The three companion repositories were inspected through their README and relevant owning documents: event lifecycle, guide and live venue/delivery checklist; employee lifecycle and evidence boundaries; HR work design, communications, adjustment/system workflows and meeting checklist. The supporting documents listed in the source register were retrieved and relevant content examined. This was targeted review for the workplace scope, not an exhaustive audit of all files in the companion or supporting repositories. Companion guides have not yet been authored or cross-reviewed as new manuscripts.

The permitted external routes were restricted to the 13 explicitly linked by the primary workspace source. Government/HSE/Acas pages, BSI overview/catalogue pages and the RNIB reference PDF were retrieved for scoped source orientation; RNIB redirected to its media PDF. No new external research sources were added. The guide uses these as reference routes, avoids new numerical specifications, and does not assert full standards review, current legal applicability to a particular workplace or professional design approval. Publication/overview access does not establish inspection of full technical standards.

## 3. Deterministic coverage and link checks

Local checks were performed on the generated final guide and traceability documents, rather than relying on a claim in the draft.

| Check | Observed result |
| --- | --- |
| Primary tracked files compared with GitHub blob manifest | 20/20 matched. |
| AW identifiers and ordering | 21/21, exactly AW-01 through AW-21 in each deliverable; unchanged order. |
| Original full prompts and P/N/C tags | All 21 exact prompts matched the source in traceability; tags checked in main guide. |
| Thematic coverage | Four original themes, preserved. |
| Required individual fields | All 21 entries contain source, outcome, barrier/reason, approach, trade-off, two illustrative examples, responsibility, evidence, test limitations and cross-references. |
| Illustrations | 42 labelled fictional examples (two per requirement); no actual participant claims. |
| Chapter and index coverage | 20 numbered chapters in the requested order, five parts, 21 requirement index rows. |
| Markdown top-level headings | One document title in each of the guide and traceability. |
| Links | 205 unique link instances across the guide and traceability (151 distinct targets overall); no missing local target, invalid locally checked heading anchor, out-of-range source line anchor or unpermitted external URL. |
| Source identity | Inspected supporting files recorded by Git blob hash in the register; versions/dates shown where explicit opening metadata is provided. |
| External routes | All 13 retrieved from the exact primary-source links; not a broad research or legal review. |

Link validation used the matching locally retrieved source text and GitHub-style heading-anchor generation. It establishes the presence of the local file, expected heading or line in the inspected snapshot, not perpetual validity of a mutable branch link or rendering in every Markdown environment. Source root availability was established through the connector. External redirects, amendments and availability may change.

## 4. Existing primary repository regression tests

The baseline unit suite was run in the reconstructed, byte-verified snapshot after installing the repository's pinned requirements. An initial invocation failed to import the missing `huggingface_hub` dependency. After installing the declared requirements, the rerun completed successfully: **31 tests ran; 31 passed, 0 failed, 0 errors**.

Commands used:

```sh
python -m pip install -r huggingface/requirements.txt
python -m unittest discover -s tests -v
python scripts/export_huggingface.py --check-only
```

The exporter check-only command returned 13 agent topics, 21 checklist items, 49 local links and 10 declared source files. No live publishing occurred; the publisher's test fixtures simulate network/publication behaviour.

Relevant actual suite methods in [tests/test_workspace_huggingface.py](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py) include:

| Test method | What it checks | Limit |
| --- | --- | --- |
| `test_all_twenty_one_full_items_retain_context_tags_and_offsets` | All 21 exported prompts, exact source offsets, tags, shared context and non-evidence/authority flags | Export fidelity, not workplace usability |
| `test_missing_checklist_item_stops_export` | A deliberately changed/missing AW identifier rejects export | Catalogue integrity only |
| `test_schema_and_example_are_complete_separate_resources` | Full schema/example preserved separately; example remains illustrative | No evidence of any real finding |
| `test_schema_rejects_invented_pass_without_evidence` | Invalid synthetic pass record rejected | Does not validate actual evidence quality |
| `test_schema_enforces_real_calendar_dates` | Invalid calendar date rejected | Does not prove an actual review took place |
| `test_example_cannot_be_promoted_to_real_record` | Synthetic blank example cannot be reclassified as a real record | Does not guarantee privacy or truth |
| Other 25 tests | Source/export configuration, licence, consistency, deterministic output, publication guards and simulated failure handling | No actual building access or live publishing tested |

The primary repository has no directly corresponding executable physical workplace-access test for any of AW-01–AW-21. Each guide section explicitly says so and provides proposed scoped evaluation approaches. The relevant supporting QA plan tests, Keyboard-T01 and AUTO-08, were inspected and linked only as conditional digital interface checks. They were not run against a real workplace system and do not assess physical controls, a premises route, whole-task access or safety. No test ID was invented or relabelled as a workplace test.

## 5. Cross-guide consistency

The guide retains the four areas' respective boundaries. The workplace source owns physical and operational access; lifecycle owns employee stages and transitions; corporate events owns the configured event and its planning; HR owns support, adjustment coordination and management processes. Cross-references identify overlaps without duplicating whole companion sections. The responsibility model distinguishes the people identifying barriers, coordinating them, controlling the feature, authorising changes, delivering, verifying and maintaining. Role suggestions remain to be confirmed locally.

The five source workflow statuses and their five check results are reproduced exactly. Unknown and not tested are not passes; not applicable requires scope, rationale and an accepted decision. Reports, observations, proposals, decisions and verification remain separate. The QA plan and events framework use separate assessment/evidence vocabularies; no automatic merger of results is proposed.

The guide treats access preferences, temporary and fluctuating needs, Deaf and neurodivergent identities, chosen assistance, privacy and dignity without assigning fixed needs to categories. It preserves the distinction between satisfaction, intended emotional qualities and actual safety. It does not infer feelings, legal compliance, a diagnosis, or participant experience from a check.

## 6. Editorial readability review

This was a desk-based review by the drafting agent using the following audience lenses; it is not a claim of consultation with those readers.

| Reader perspective | Editorial check and outcome |
| --- | --- |
| Architect / building designer | Design-stage and connected-journey guidance is separated from specialist specification; no unsupported dimensions or equipment design prescriptions. |
| Workplace / interior designer | Work positions, layout, lighting, sound, choices, shared and welfare areas are explained through activities and competing needs. |
| Facilities / estates manager | Version updates, temporary arrangements, busy periods, maintenance and actual verification are explicit; role assumptions remain conditional. |
| HR professional / manager | Confidential adjustment coordination, systemic referrals, individual support and job/role changes linked without assigning all physical decisions to HR. |
| Disabled employee | A reader can start with a barrier and navigate to the relevant requirement, responsibilities and review route; no diagnosis or unsafe demonstration is a routine prerequisite. |
| Contractor / client / visitor | Arrival instructions, operating hours, orientation, reception, welfare and emergency dependencies are addressed. |
| Procurement / safety teams | Source status, applicable requirements, project evidence, qualified advice and limitations distinguish recommended practice from assurance or statutory duties. |

Review also checked consistent British English, descriptive links, short explanatory paragraphs and a single main title with nested headings. Tables are used for roles, statuses, index and sources, not as a substitute for individual explanations. The exact menu labels and technical identifiers of owning sources remain unchanged. The repeated common test limitations intentionally remain visible with each AW item for standalone or retrieved reading.

## 7. Acceptance criteria disposition

| Criterion | Result |
| --- | --- |
| 1–5: all AW requirements, clear explanations, barriers, design approaches and operational implications | Covered by 21 entries and application chapters. |
| 6–7: roles and practical examples | Covered; all examples illustrative and roles locally confirmed rather than assigned. |
| 8: genuine tests | Existing method names and relevant conditional web checks linked; no direct physical executable tests available. |
| 9: source grounding | AW entries mapped to source prompts, review guide and targeted supporting sources; editorial options and illustrations identified as such. Technical/legal assertions limited to source scope. |
| 10–11: companion and permitted external links | Mapped to actual retrieved documents and only primary-linked external routes. |
| 12–13: plain British English and standalone coherence | Desk review completed; actual human readability feedback not collected. |
| 14: no unsupported legal or technical claims | No invented dimensions, evacuation methods, legal applicability decisions or certification; source context and competent judgement required. |
| 15: all three deliverables | Produced and checked locally. |
| 16: four-guide consistency | Existing companion guidance and stated ownership boundaries mapped; future new companion manuscripts not available for cross-manuscript review. |

## 8. Unresolved limitations and next steps

- Owner approval and independent editorial review remain necessary before declaring the guide formally published or adopted. The first edition has no newly appointed operational owner or named approval.
- A professionally competent project-specific assessment, current primary requirements and appropriate user feedback are necessary where this guide informs a live design. No real workplace, equipment, safety arrangement, digital deployment or employee experience was inspected.
- Supporting source coverage was purpose-led rather than a complete cross-repository audit; the source register identifies the documents inspected. No claim is made that every recommendation in every related repository was reconciled.
- The external landing pages/available excerpts establish source routes, not a full standards review, legislative audit or legal interpretation. Rights remain with the original publishers.
- The three other new guides are not yet available. Their terminology, cross-links, evidence conventions and boundaries should be checked against this guide as they are developed.
- The existing primary exporter rejects unclassified committed substantive files. If the owner subsequently adds the new guide to the GitHub repository, decide which files are publication/training content. Add the approved guidance to the explicit inventory and update navigation and affected tests as appropriate; keep editorial validation and traceability treatment deliberate rather than accidentally publishing them. Some baseline tests assert the existing seven-document count and will need review if approved publication content expands. Rerun the relevant validation/export checks before merging. No repository or dataset was modified during the original editorial review. The subsequent integration classifies the main guide for export and the traceability and validation documents for repository-only use.
- The stale statement in the reviewed AGENTS.md about installed export tooling was identified for correction during guide integration.

This report describes the checks actually performed, not a certificate of validity for workplaces or a claim that the document is approved policy.
