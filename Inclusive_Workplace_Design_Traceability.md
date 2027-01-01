---
title: "Inclusive Workplace Design — Requirements and Source Traceability"
version: "1.0.0"
updated: "2027-01-01"
owner: "Double FW Ltd"
license: "MIT"
language: "en-GB"
status: "editorial_guidance_for_local_adoption"
artifact_type: "repository_only_source_traceability"
source_checklist: "Accessible_Workspaces_Design_Checklist.md"
source_checklist_version: "1.2.0"
reviewed_source_commit: "9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5"
---

# Inclusive Workplace Design — Requirements and Source Traceability

**Double FW Ltd | 1 January 2027 | Companion to the [main guide](Inclusive_Workplace_Design_Guide.md)**

The source checklist has no separate formal item titles. Each source prompt is reproduced in full and mapped to an editorial heading without changing its identifier or P/N/C tags. Outcomes and evaluation methods are guidance, not observed findings. Source paths link to the actual lines; the main guide source register contains inspected blob hashes, permitted external reference status and scope limitations. All 21 prompts are in the four original thematic groups.

## 1. Knowing where you are

### AW-01: Pre-arrival information

**Source:** [AW-01 — 1. Knowing where you are](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L23) (P/N/C).

**Original prompt (verbatim):** Send an accessible pre-arrival guide: entrance, step-free route, parking/drop-off, public transport, reception, lifts, work areas, meeting rooms, toilets, break and quiet spaces, assistance-dog facilities and how to request an adjustment. State known temporary barriers and an alternative route.

**Guide section:** [AW-01: Pre-arrival information](Inclusive_Workplace_Design_Guide.md#aw-01-pre-arrival-information).

**Intended outcome:** A person can plan attendance and choose a usable route, destination and support before travelling.

**Barrier and design/operation coverage:** Uncertainty about entrances, transport, lifts or welfare facilities can turn an apparently routine visit into repeated enquiries, missed work or an abandoned visit. Saying the building is accessible leaves the person to discover which features actually exist. Commission a guide from the actual arrival-to-work journey. Include entrances, step-free routes, parking and drop-off, transport, reception, lifts, work and meeting spaces, toilets, breaks, quiet spaces, assistance-dog facilities and a private adjustment contact. Separate known facts from temporary barriers and give a usable alternative. Publish in a readable, adaptable form; provide usable text directions alongside maps. Facilities should own factual updates and communications should check the delivered format. Reissue material changes to people expected to attend, including contractors.

**Evaluation:** Compare the published guide with the actual route and opening hours; ask a reader unfamiliar with the site to plan an arrival and locate facilities safely. Record version, dates, format, omissions and whether temporary alternatives are confirmed. A successful reading does not prove route usability.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-02](Inclusive_Workplace_Design_Guide.md#aw-02-maps-signs-and-orientation), [AW-03](Inclusive_Workplace_Design_Guide.md#aw-03-sensory-information-and-predictable-reception), [AW-04](Inclusive_Workplace_Design_Guide.md#aw-04-consistent-names-and-current-wayfinding), [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-08](Inclusive_Workplace_Design_Guide.md#aw-08-quieter-routes-and-equivalent-security-access), [AW-18](Inclusive_Workplace_Design_Guide.md#aw-18-accessible-induction-instructions-and-feedback).

**Supporting Double-FW resources:** [Email accessibility](https://github.com/Double-FW/Accessible-Email-Design/blob/main/Email_Accessibility.md#3-logical-reading-order) — Sections 3–8, 11, 15–16: readable structure, alternatives, links and pre-send checks. [Accessible documentation design](https://github.com/Double-FW/Accessible_Digital_and_Printed_Documents/blob/main/Accessible_documentation_design.md#1-define-the-reading-experience) — Sections 1–5, 7 and 10: reading tasks, structure, text alternatives and delivered-format verification. [Corporate event lifecycle](https://github.com/Double-FW/Inclusive-Corporate-Events/blob/main/Disabled-Attendee-Corporate-Event-Lifecycle.md#lc-04-arrival-orientation-and-joining) — LC-00–LC-06, especially LC-03–LC-05: venue configuration, visitor journeys, communication and participation. [Accessibility in the employee lifecycle](https://github.com/Double-FW/Disabled-Employee-Lifecycle/blob/main/Accessibility%20in%20the%20Employee%20Lifecycle.md#applying-the-framework-and-reviewing-transitions) — Phases 2–6, transitions and manager capability: continuity of access through work and changes.

**Permitted references:** [Approved Document M, Volume 2](https://www.gov.uk/government/publications/access-to-and-use-of-buildings-approved-document-m) — Publication page, updated 1 October 2024; relevant England building work, not an existing workplace assessment.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-02: Maps, signs and orientation

**Source:** [AW-02 — 1. Knowing where you are](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L24) (N/C).

**Original prompt (verbatim):** Provide accessible digital and on-site maps with clear room names, “you are here”, landmarks and routes. Use plain-language, large, legible signs in predictable locations; pair visual information with tactile information where useful. Do not rely on colour alone.

**Guide section:** [AW-02: Maps, signs and orientation](Inclusive_Workplace_Design_Guide.md#aw-02-maps-signs-and-orientation).

**Intended outcome:** People can identify their location and make informed navigation decisions through more than one mode.

**Barrier and design/operation coverage:** An unlabelled floor plan that uses colour for destinations can be meaningless without sight or difficult to interpret under pressure. A sign visible only after a junction leads to unnecessary backtracking. Use stable names and identifiable decision points, clear location and destination labels, landmarks, legible signs placed consistently and suitable tactile information where useful. For digital maps, provide ordered directions with floor, entrance, lift connections and known route features. Do not depend on colour or assume a map replaces instructions. Specify the information and its maintenance alongside physical signage. Have specialists assess tactile design in context.

**Evaluation:** Walk representative destinations in normal conditions, inspect sign visibility and consistency, and review digital directions with relevant interaction methods. Record conditions and remaining unknowns, especially tactile suitability; do not assume any particular cue works for everyone.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests. For relevant web interface work, use [Keyboard-T01](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#keyboard-t01-keyboard-operation) and [AUTO-08](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#auto-08-component-names-and-aria) within their stated scope; record actual task and AT evidence separately.

**Related AW:** [AW-01](Inclusive_Workplace_Design_Guide.md#aw-01-pre-arrival-information), [AW-04](Inclusive_Workplace_Design_Guide.md#aw-04-consistent-names-and-current-wayfinding), [AW-07](Inclusive_Workplace_Design_Guide.md#aw-07-identifiable-hazards-and-decision-points), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-18](Inclusive_Workplace_Design_Guide.md#aw-18-accessible-induction-instructions-and-feedback).

**Supporting Double-FW resources:** [Accessible maps and complex graphics](https://github.com/Double-FW/Accessible_Charts_Graphs_and_Maps/blob/main/Inclusive_Design_Charts_Maps_and_Complex_Graphics.md#92-routes-and-indoor-wayfinding) — Step 9.2: routes and indoor wayfinding; verified, reported and unknown information. [Accessible documentation design](https://github.com/Double-FW/Accessible_Digital_and_Printed_Documents/blob/main/Accessible_documentation_design.md#1-define-the-reading-experience) — Sections 1–5, 7 and 10: reading tasks, structure, text alternatives and delivered-format verification.

**Permitted references:** [Building Sight](https://www.rnib.org.uk/documents/3205/Building_Sight_2023_lGasFEr.pdf) — 2023 PDF, redirects to RNIB media; reference route checked, not a complete professional design review. [PAS 6463:2022 Design for the mind](https://www.bsigroup.com/en-GB/insights-and-media/insights/brochures/pas-6463-design-for-the-mind-neurodiversity-and-the-built-environment/) — Publication/overview page only; full standard not assessed.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-03: Sensory information and predictable reception

**Source:** [AW-03 — 1. Knowing where you are](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L25) (C/N).

**Original prompt (verbatim):** Explain the sensory environment before arrival: likely noise, lighting, smells, crowded periods, and available quieter routes and spaces. Make reception and visitor procedures predictable, with a named contact and an alternative to a phone-only check-in.

**Guide section:** [AW-03: Sensory information and predictable reception](Inclusive_Workplace_Design_Guide.md#aw-03-sensory-information-and-predictable-reception).

**Intended outcome:** People can anticipate conditions and arrival procedures and select a suitable way to enter.

**Barrier and design/operation coverage:** Unpredictable waiting, crowded reception, buzzing equipment or phone-only arrival can create unnecessary uncertainty or make communication impossible. People may have different sensory preferences even in the same space. Describe likely noise, lighting, smells, busy times, quieter routes and available spaces with honest limitations. Explain the sequence of reception and visitor procedures, who to contact and a non-phone alternative. Observe real arrival periods rather than assuming conditions from the empty building. Coordinate visitor instructions with security and facilities; revise descriptions after changes.

**Evaluation:** Review arrival at different times and test the actual alternate contact. Ask whether the instructions allowed informed preparation, not whether a participant felt a particular emotion. Note variability and unobserved conditions.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-01](Inclusive_Workplace_Design_Guide.md#aw-01-pre-arrival-information), [AW-08](Inclusive_Workplace_Design_Guide.md#aw-08-quieter-routes-and-equivalent-security-access), [AW-12](Inclusive_Workplace_Design_Guide.md#aw-12-lighting-acoustics-and-control-of-distraction), [AW-16](Inclusive_Workplace_Design_Guide.md#aw-16-low-stimulation-space-and-working-choices), [AW-18](Inclusive_Workplace_Design_Guide.md#aw-18-accessible-induction-instructions-and-feedback).

**Supporting Double-FW resources:** [Corporate event lifecycle](https://github.com/Double-FW/Inclusive-Corporate-Events/blob/main/Disabled-Attendee-Corporate-Event-Lifecycle.md#lc-04-arrival-orientation-and-joining) — LC-00–LC-06, especially LC-03–LC-05: venue configuration, visitor journeys, communication and participation. [Email accessibility](https://github.com/Double-FW/Accessible-Email-Design/blob/main/Email_Accessibility.md#3-logical-reading-order) — Sections 3–8, 11, 15–16: readable structure, alternatives, links and pre-send checks. [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change.

**Permitted references:** [PAS 6463:2022 Design for the mind](https://www.bsigroup.com/en-GB/insights-and-media/insights/brochures/pas-6463-design-for-the-mind-neurodiversity-and-the-built-environment/) — Publication/overview page only; full standard not assessed. [Adjustments for neurodiversity](https://www.acas.org.uk/reasonable-adjustments/adjustments-for-neurodiversity) — Examples and individual support; not a fixed needs profile.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-04: Consistent names and current wayfinding

**Source:** [AW-04 — 1. Knowing where you are](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L26) (N/C).

**Original prompt (verbatim):** Keep room names, door numbers, booking systems and signs consistent. Update maps and instructions when furniture, routes or room uses change. QR codes, apps and indoor navigation can supplement physical information but must not be the only way to find a destination.

**Guide section:** [AW-04: Consistent names and current wayfinding](Inclusive_Workplace_Design_Guide.md#aw-04-consistent-names-and-current-wayfinding).

**Intended outcome:** People can recognise destinations across booking, signs, maps and instructions without translating inconsistent labels.

**Barrier and design/operation coverage:** A calendar says Cedar, a door says 4.18 and a map says Training Room. People spend time reconciling the names, may enter the wrong room and can miss a meeting. Create a consistent naming relationship between physical rooms and digital systems; use matching room names and numbers in messages and maps. Assign update responsibility whenever a room, route or furniture arrangement changes. Keep usable on-site information independent of QR codes, apps or indoor navigation. Test temporary instructions when a room is repurposed.

**Evaluation:** Select actual bookings and compare their destinations with current on-site cues, including routes during a change. Try reaching them without a device. Record mismatches and time of review; test the booking interface separately.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests. For relevant web interface work, use [Keyboard-T01](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#keyboard-t01-keyboard-operation) and [AUTO-08](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#auto-08-component-names-and-aria) within their stated scope; record actual task and AT evidence separately.

**Related AW:** [AW-01](Inclusive_Workplace_Design_Guide.md#aw-01-pre-arrival-information), [AW-02](Inclusive_Workplace_Design_Guide.md#aw-02-maps-signs-and-orientation), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-13](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings), [AW-21](Inclusive_Workplace_Design_Guide.md#aw-21-rechecking-after-changes).

**Supporting Double-FW resources:** [Accessible maps and complex graphics](https://github.com/Double-FW/Accessible_Charts_Graphs_and_Maps/blob/main/Inclusive_Design_Charts_Maps_and_Complex_Graphics.md#92-routes-and-indoor-wayfinding) — Step 9.2: routes and indoor wayfinding; verified, reported and unknown information. [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [Accessibility QA plan](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#recording-results) — Keyboard-T01, AUTO-08 and recording results: scoped web interface checks.

**Permitted references:** [Building Sight](https://www.rnib.org.uk/documents/3205/Building_Sight_2023_lGasFEr.pdf) — 2023 PDF, redirects to RNIB media; reference route checked, not a complete professional design review.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

## 2. The route to where you work

### AW-05: Continuous usable step-free routes

**Source:** [AW-05 — 2. The route to where you work](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L30) (P).

**Original prompt (verbatim):** Provide a continuous, usable step-free route from arrival to every necessary work and welfare facility, including meeting rooms, kitchens, toilets and rest areas. Check clear door openings, manoeuvring space, thresholds, door forces and controls against applicable design guidance and actual users and equipment; a nominal door width alone does not establish access.

**Guide section:** [AW-05: Continuous usable step-free routes](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes).

**Intended outcome:** All necessary destinations can be reached and used via a connected step-free route, within the scoped conditions.

**Barrier and design/operation coverage:** An entrance ramp is of little value when a heavy door beyond it, a narrow approach or lack of turning space prevents access to the desk, toilet or meeting room. A single measurement does not represent the whole task. Map the complete arrival-to-work-and-welfare route. Ask competent access/building professionals to assess openings, thresholds, forces, controls, manoeuvring and relevant equipment against the applicable design context. Coordinate furniture, door specification and layout with the routes. Maintain the route during occupancy and works; agree effective interim arrangements if it is interrupted. Consider the actual work and destinations, not just the reception area.

**Evaluation:** Inspect the complete route with appropriate measurements and safe representative tasks, recording equipment, conditions, limitations and unresolved destinations. Do not ask a person to attempt a known unsafe route. Verify after installation rather than relying on drawings.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-01](Inclusive_Workplace_Design_Guide.md#aw-01-pre-arrival-information), [AW-06](Inclusive_Workplace_Design_Guide.md#aw-06-usable-door-and-lift-controls-and-clear-routes), [AW-07](Inclusive_Workplace_Design_Guide.md#aw-07-identifiable-hazards-and-decision-points), [AW-08](Inclusive_Workplace_Design_Guide.md#aw-08-quieter-routes-and-equivalent-security-access), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-10](Inclusive_Workplace_Design_Guide.md#aw-10-choice-of-usable-work-positions), [AW-15](Inclusive_Workplace_Design_Guide.md#aw-15-usable-welfare-and-shared-amenities), [AW-19](Inclusive_Workplace_Design_Guide.md#aw-19-inclusive-emergency-arrangements).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [Corporate event lifecycle](https://github.com/Double-FW/Inclusive-Corporate-Events/blob/main/Disabled-Attendee-Corporate-Event-Lifecycle.md#lc-04-arrival-orientation-and-joining) — LC-00–LC-06, especially LC-03–LC-05: venue configuration, visitor journeys, communication and participation.

**Permitted references:** [Approved Document M, Volume 2](https://www.gov.uk/government/publications/access-to-and-use-of-buildings-approved-document-m) — Publication page, updated 1 October 2024; relevant England building work, not an existing workplace assessment. [BS 8300-1 External environment code of practice](https://knowledge.bsigroup.com/products/design-of-an-accessible-and-inclusive-built-environment-external-environment-code-of-practice) — Catalogue page only; full standard not assessed. [BS 8300-2 Buildings code of practice](https://knowledge.bsigroup.com/products/design-of-an-accessible-and-inclusive-built-environment-buildings-code-of-practice) — Catalogue page only; full standard not assessed. [Employers' duties in protecting disabled people at work](https://www.hse.gov.uk/disability/employers-duties/index.htm) — Overview of employer health, safety and welfare duties; applicability requires actual context.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-06: Usable door and lift controls and clear routes

**Source:** [AW-06 — 2. The route to where you work](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L31) (P/N).

**Original prompt (verbatim):** Position door and lift controls consistently, visibly and within seated reach; make essential controls usable without fine dexterity. Provide visual and audible lift information and tactile controls where appropriate. Keep routes clear of boxes, bins, cables and temporary sets.

**Guide section:** [AW-06: Usable door and lift controls and clear routes](Inclusive_Workplace_Design_Guide.md#aw-06-usable-door-and-lift-controls-and-clear-routes).

**Intended outcome:** People can find, reach and operate essential controls and receive relevant lift information, with circulation kept usable.

**Barrier and design/operation coverage:** A lift exists but its controls cannot be reached or operated from a seated position, or essential floor information is available in only one mode. Boxes or cables can also make an otherwise usable route fail. Specify consistent, visible, appropriately reachable controls and alternatives to reliance on fine dexterity. Arrange visual and audible lift information and suitable tactile controls with competent input. Verify the installed arrangement and normal operating state. Include route clearance in delivery, storage, cleaning and production arrangements; ensure staff know where temporary items belong.

**Evaluation:** Inspect controls in situ, check actual reach, operability and information modes with competent support and appropriate equipment. Observe busy conditions. Evidence a maintained clear route and record any untested failures or conditions.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-07](Inclusive_Workplace_Design_Guide.md#aw-07-identifiable-hazards-and-decision-points), [AW-08](Inclusive_Workplace_Design_Guide.md#aw-08-quieter-routes-and-equivalent-security-access), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-21](Inclusive_Workplace_Design_Guide.md#aw-21-rechecking-after-changes).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change.

**Permitted references:** [Approved Document M, Volume 2](https://www.gov.uk/government/publications/access-to-and-use-of-buildings-approved-document-m) — Publication page, updated 1 October 2024; relevant England building work, not an existing workplace assessment. [BS 8300-2 Buildings code of practice](https://knowledge.bsigroup.com/products/design-of-an-accessible-and-inclusive-built-environment-buildings-code-of-practice) — Catalogue page only; full standard not assessed. [Building Sight](https://www.rnib.org.uk/documents/3205/Building_Sight_2023_lGasFEr.pdf) — 2023 PDF, redirects to RNIB media; reference route checked, not a complete professional design review.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-07: Identifiable hazards and decision points

**Source:** [AW-07 — 2. The route to where you work](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L32) (N/C).

**Original prompt (verbatim):** Make changes in level, glazed doors, stairs and decision points identifiable through lighting, contrast, signs and appropriate tactile cues. Avoid glare and confusing surface patterns. Have a specialist design any tactile guiding surface so it does not create a trip or wheelchair barrier.

**Guide section:** [AW-07: Identifiable hazards and decision points](Inclusive_Workplace_Design_Guide.md#aw-07-identifiable-hazards-and-decision-points).

**Intended outcome:** People can detect and interpret level changes, glazing, stairs and navigation decisions, without introducing new hazards.

**Barrier and design/operation coverage:** Reflective lighting, visually confusing patterns or an unexpected level change can hide a hazard or make the direction unclear. A tactile feature chosen without route context may hinder wheeled movement. Assess the visibility and legibility of relevant features from different positions and lighting conditions. Coordinate appropriate contrast, signs and lighting; seek specialist design for tactile guiding surfaces and interactions with circulation. Review actual installation and consider glare and surface patterns. Ensure changes in layout do not introduce unnoticed obstacles.

**Evaluation:** Inspect defined decision points and changes in level at relevant times; specialist assesses tactile, lighting and contrast features. Record method, conditions, photographs or measurements where appropriate and limitations; perceived confidence is not proof of safety.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-02](Inclusive_Workplace_Design_Guide.md#aw-02-maps-signs-and-orientation), [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-06](Inclusive_Workplace_Design_Guide.md#aw-06-usable-door-and-lift-controls-and-clear-routes), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-12](Inclusive_Workplace_Design_Guide.md#aw-12-lighting-acoustics-and-control-of-distraction).

**Supporting Double-FW resources:** [Accessible maps and complex graphics](https://github.com/Double-FW/Accessible_Charts_Graphs_and_Maps/blob/main/Inclusive_Design_Charts_Maps_and_Complex_Graphics.md#92-routes-and-indoor-wayfinding) — Step 9.2: routes and indoor wayfinding; verified, reported and unknown information. [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change.

**Permitted references:** [Approved Document M, Volume 2](https://www.gov.uk/government/publications/access-to-and-use-of-buildings-approved-document-m) — Publication page, updated 1 October 2024; relevant England building work, not an existing workplace assessment. [BS 8300-2 Buildings code of practice](https://knowledge.bsigroup.com/products/design-of-an-accessible-and-inclusive-built-environment-buildings-code-of-practice) — Catalogue page only; full standard not assessed. [Building Sight](https://www.rnib.org.uk/documents/3205/Building_Sight_2023_lGasFEr.pdf) — 2023 PDF, redirects to RNIB media; reference route checked, not a complete professional design review. [PAS 6463:2022 Design for the mind](https://www.bsigroup.com/en-GB/insights-and-media/insights/brochures/pas-6463-design-for-the-mind-neurodiversity-and-the-built-environment/) — Publication/overview page only; full standard not assessed.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-08: Quieter routes and equivalent security access

**Source:** [AW-08 — 2. The route to where you work](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L33) (P/C).

**Original prompt (verbatim):** Offer a quieter route where feasible. Ensure security gates, turnstiles and reception procedures have an equally dignified accessible route, usable during normal hours and out of hours.

**Guide section:** [AW-08: Quieter routes and equivalent security access](Inclusive_Workplace_Design_Guide.md#aw-08-quieter-routes-and-equivalent-security-access).

**Intended outcome:** People have dignified usable access through security during the hours their tasks require, with quieter options where feasible.

**Barrier and design/operation coverage:** A staff turnstile may exclude some users; an unlocked alternative that depends on a particular guard might disappear at night. A crowded entrance may be hard to tolerate or navigate. Investigate actual entry steps: credentials, call systems, gates, waiting areas and staff availability. Provide an accessible security route with comparable independence, privacy and dignity, including out of hours. Explore feasible quieter routes and communicate their conditions. Coordinate physical controls and the digital entry interface; agree support coverage and a fallback for failure.

**Evaluation:** Test the complete authorised entry task at relevant hours and with real interface configurations; compare delay, privacy, dignity and assistance. Record whether quiet routes actually exist and untested periods. Do not publish confidential security details.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests. For relevant web interface work, use [Keyboard-T01](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#keyboard-t01-keyboard-operation) and [AUTO-08](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#auto-08-component-names-and-aria) within their stated scope; record actual task and AT evidence separately.

**Related AW:** [AW-01](Inclusive_Workplace_Design_Guide.md#aw-01-pre-arrival-information), [AW-03](Inclusive_Workplace_Design_Guide.md#aw-03-sensory-information-and-predictable-reception), [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-06](Inclusive_Workplace_Design_Guide.md#aw-06-usable-door-and-lift-controls-and-clear-routes), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-13](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [Corporate event lifecycle](https://github.com/Double-FW/Inclusive-Corporate-Events/blob/main/Disabled-Attendee-Corporate-Event-Lifecycle.md#lc-04-arrival-orientation-and-joining) — LC-00–LC-06, especially LC-03–LC-05: venue configuration, visitor journeys, communication and participation. [Accessibility QA plan](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#recording-results) — Keyboard-T01, AUTO-08 and recording results: scoped web interface checks.

**Permitted references:** [Approved Document M, Volume 2](https://www.gov.uk/government/publications/access-to-and-use-of-buildings-approved-document-m) — Publication page, updated 1 October 2024; relevant England building work, not an existing workplace assessment. [BS 8300-2 Buildings code of practice](https://knowledge.bsigroup.com/products/design-of-an-accessible-and-inclusive-built-environment-buildings-code-of-practice) — Catalogue page only; full standard not assessed. [PAS 6463:2022 Design for the mind](https://www.bsigroup.com/en-GB/insights-and-media/insights/brochures/pas-6463-design-for-the-mind-neurodiversity-and-the-built-environment/) — Publication/overview page only; full standard not assessed.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-09: Route reliability during normal operations

**Source:** [AW-09 — 2. The route to where you work](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L34) (P/N/C).

**Original prompt (verbatim):** Inspect routes after layout changes and during busy periods. Include deliveries, cleaning, filming or event setups in the inspection; a route that works only when the building is empty is not reliable.

**Guide section:** [AW-09: Route reliability during normal operations](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations).

**Intended outcome:** Usable routes remain available when the workplace is busy or reconfigured.

**Barrier and design/operation coverage:** A route assessed on an empty morning may be blocked by cleaning, deliveries, cables, rearranged desks or a temporary film set. Access then becomes a matter of luck. Build route review into layout decisions, cleaning, deliveries, filming and event setup. Identify who can resolve obstructions and communicate changes; establish interim access before changing circulation. Use appropriate inspections of actual occupied layouts and busy periods. Make rechecking an operational handover responsibility, not only a design sign-off.

**Evaluation:** Compare routes at relevant setup and busy times, document obstruction, task and conditions, verify a corrective change, and record periods not inspected. A single empty-site photograph cannot establish ongoing reliability.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-04](Inclusive_Workplace_Design_Guide.md#aw-04-consistent-names-and-current-wayfinding), [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-06](Inclusive_Workplace_Design_Guide.md#aw-06-usable-door-and-lift-controls-and-clear-routes), [AW-07](Inclusive_Workplace_Design_Guide.md#aw-07-identifiable-hazards-and-decision-points), [AW-08](Inclusive_Workplace_Design_Guide.md#aw-08-quieter-routes-and-equivalent-security-access), [AW-14](Inclusive_Workplace_Design_Guide.md#aw-14-meeting-and-hybrid-participation), [AW-21](Inclusive_Workplace_Design_Guide.md#aw-21-rechecking-after-changes).

**Supporting Double-FW resources:** [Corporate event lifecycle](https://github.com/Double-FW/Inclusive-Corporate-Events/blob/main/Disabled-Attendee-Corporate-Event-Lifecycle.md#lc-04-arrival-orientation-and-joining) — LC-00–LC-06, especially LC-03–LC-05: venue configuration, visitor journeys, communication and participation. [Employee services runbook](https://github.com/Double-FW/Accessibility_Programme_Runbooks/blob/main/runbooks/employee-services.md#e02--route-systemic-barriers-and-confidential-support) — E01–E06: dependencies, systemic repair and confidential support, baseline, delivery and review.

**Permitted references:** [Employers' duties in protecting disabled people at work](https://www.hse.gov.uk/disability/employers-duties/index.htm) — Overview of employer health, safety and welfare duties; applicability requires actual context. [Approved Document M, Volume 2](https://www.gov.uk/government/publications/access-to-and-use-of-buildings-approved-document-m) — Publication page, updated 1 October 2024; relevant England building work, not an existing workplace assessment.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

## 3. The work area and shared facilities

### AW-10: Choice of usable work positions

**Source:** [AW-10 — 3. The work area and shared facilities](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L38) (P).

**Original prompt (verbatim):** Provide a choice of work positions with clear approach and turning space, reachable storage, sockets and controls, and tables suitable for different bodies and mobility equipment. Make height-adjustable desks, supportive seating, footrests or alternative input devices available where needed; avoid assuming one standard desk suits everyone.

**Guide section:** [AW-10: Choice of usable work positions](Inclusive_Workplace_Design_Guide.md#aw-10-choice-of-usable-work-positions).

**Intended outcome:** People can approach, position themselves and reach the equipment they need for meaningful work.

**Barrier and design/operation coverage:** A shared desk may be technically adjustable but cannot accommodate equipment under it; sockets or storage may be out of reach. Uniform furniture can limit choice and create dependence. Define the work tasks, bodies, equipment and reach needs with the people using the space. Provide a range of suitable positions, approach and turning space, reachable storage, sockets and controls; consider height adjustment, supportive seating, footrests and alternative input devices according to need. Include setup, booking and reset arrangements for shared desks. Obtain competent assessment for specialist needs.

**Evaluation:** Check approach, manoeuvring, reach and actual representative work using relevant equipment and settings; record which positions and tasks were checked. Do not infer suitability for everybody from a furniture catalogue.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-11](Inclusive_Workplace_Design_Guide.md#aw-11-display-screen-workstation-assessment), [AW-12](Inclusive_Workplace_Design_Guide.md#aw-12-lighting-acoustics-and-control-of-distraction), [AW-13](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings), [AW-16](Inclusive_Workplace_Design_Guide.md#aw-16-low-stimulation-space-and-working-choices), [AW-17](Inclusive_Workplace_Design_Guide.md#aw-17-confidential-adjustments-and-review).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [HR adjustment workflow](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/workflows/adjustments.md#1-receive-and-acknowledge) — W1: receive, interim access, explore, decide, verify, reopen.

**Permitted references:** [BS 8300-2 Buildings code of practice](https://knowledge.bsigroup.com/products/design-of-an-accessible-and-inclusive-built-environment-buildings-code-of-practice) — Catalogue page only; full standard not assessed. [Display screen equipment assessment](https://www.hse.gov.uk/msd/dse/assessment.htm) — Guidance on assessment of relevant workstations; no individual assessment performed.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-11: Display-screen workstation assessment

**Source:** [AW-11 — 3. The work area and shared facilities](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L39) (P/N/C).

**Original prompt (verbatim):** Assess each regular display-screen workstation with the worker, including home or hybrid setups where applicable. Distinguish the applicable DSE assessment duty from additional design review; software or a self-completed checklist alone is not the whole assessment. Check chair, screen, keyboard, input devices, lighting and task demands; revisit the assessment when the person, role or equipment changes. See [HSE's DSE assessment guidance](https://www.hse.gov.uk/msd/dse/assessment.htm).

**Guide section:** [AW-11: Display-screen workstation assessment](Inclusive_Workplace_Design_Guide.md#aw-11-display-screen-workstation-assessment).

**Intended outcome:** Regular display-screen work can be performed with an individually suitable workstation and revisited when work changes.

**Barrier and design/operation coverage:** A standard desk checklist may overlook task duration, glare, input access or the actual home setup. Equal equipment does not mean equal working conditions. Review the applicable display screen equipment assessment requirement with competent staff. Involve the worker and assess chair, screen, keyboard, input devices, lighting and actual task demands, including home or hybrid settings where applicable. A software prompt or self-report can inform but not replace the assessment. Agree practical actions, revisit when person, role or equipment changes and keep relevant information private.

**Evaluation:** Retain assessment scope, findings, actions and verification of actual tasks/settings. Check changed equipment or environment. A completed questionnaire or purchase is not proof that work can be carried out without barriers.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-10](Inclusive_Workplace_Design_Guide.md#aw-10-choice-of-usable-work-positions), [AW-12](Inclusive_Workplace_Design_Guide.md#aw-12-lighting-acoustics-and-control-of-distraction), [AW-13](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings), [AW-17](Inclusive_Workplace_Design_Guide.md#aw-17-confidential-adjustments-and-review), [AW-21](Inclusive_Workplace_Design_Guide.md#aw-21-rechecking-after-changes).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [HR adjustment workflow](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/workflows/adjustments.md#1-receive-and-acknowledge) — W1: receive, interim access, explore, decide, verify, reopen. [Accessibility in the employee lifecycle](https://github.com/Double-FW/Disabled-Employee-Lifecycle/blob/main/Accessibility%20in%20the%20Employee%20Lifecycle.md#applying-the-framework-and-reviewing-transitions) — Phases 2–6, transitions and manager capability: continuity of access through work and changes.

**Permitted references:** [Display screen equipment assessment](https://www.hse.gov.uk/msd/dse/assessment.htm) — Guidance on assessment of relevant workstations; no individual assessment performed. [Employers' duties in protecting disabled people at work](https://www.hse.gov.uk/disability/employers-duties/index.htm) — Overview of employer health, safety and welfare duties; applicability requires actual context.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-12: Lighting, acoustics and control of distraction

**Source:** [AW-12 — 3. The work area and shared facilities](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L40) (N/C).

**Original prompt (verbatim):** Offer controllable task lighting, blinds and low-glare screens; manage flicker, reflections and abrupt light changes. Provide acoustic treatment and a choice of quieter focused-work spaces away from printers, kitchens and heavy footfall. Allow control over noise and visual distraction without isolating someone from their team.

**Guide section:** [AW-12: Lighting, acoustics and control of distraction](Inclusive_Workplace_Design_Guide.md#aw-12-lighting-acoustics-and-control-of-distraction).

**Intended outcome:** People can choose and control environmental conditions sufficiently for their tasks without avoidable isolation.

**Barrier and design/operation coverage:** Glare, abrupt lighting changes, reflections, noise from printers and repeated interruption can make reading, communication or sustained focus difficult. A single centrally controlled setting may exclude people with different preferences. Assess actual conditions, tasks and competing needs. Consider controllable task lighting, blinds, low-glare screens, acoustic treatment and quieter focused-work spaces away from disruptive activity, with access to collaboration. Investigate flicker, reflection and sudden transitions with competent specialists. Arrange a usable way to access environmental controls and check options in operation.

**Evaluation:** Review lighting and sound in occupied conditions, with appropriately qualified measurements where necessary and voluntary task feedback. Compare access to collaboration as well as focus. Record context, settings and limitations rather than inferring comfort.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-03](Inclusive_Workplace_Design_Guide.md#aw-03-sensory-information-and-predictable-reception), [AW-07](Inclusive_Workplace_Design_Guide.md#aw-07-identifiable-hazards-and-decision-points), [AW-10](Inclusive_Workplace_Design_Guide.md#aw-10-choice-of-usable-work-positions), [AW-11](Inclusive_Workplace_Design_Guide.md#aw-11-display-screen-workstation-assessment), [AW-14](Inclusive_Workplace_Design_Guide.md#aw-14-meeting-and-hybrid-participation), [AW-16](Inclusive_Workplace_Design_Guide.md#aw-16-low-stimulation-space-and-working-choices).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [Accessibility and inclusive experience principles](https://github.com/Double-FW/The-Little-Book-of-Accessibility/blob/main/Knowledge%20Base%20Documents/Principles.md#1-pour--satisfaction-access-and-outcomes) — Sections 1–4: experience outcomes, cognitive effort and emotional lenses.

**Permitted references:** [PAS 6463:2022 Design for the mind](https://www.bsigroup.com/en-GB/insights-and-media/insights/brochures/pas-6463-design-for-the-mind-neurodiversity-and-the-built-environment/) — Publication/overview page only; full standard not assessed. [Building Sight](https://www.rnib.org.uk/documents/3205/Building_Sight_2023_lGasFEr.pdf) — 2023 PDF, redirects to RNIB media; reference route checked, not a complete professional design review. [Display screen equipment assessment](https://www.hse.gov.uk/msd/dse/assessment.htm) — Guidance on assessment of relevant workstations; no individual assessment performed.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-13: Accessible work technology and shared settings

**Source:** [AW-13 — 3. The work area and shared facilities](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L41) (N/C).

**Original prompt (verbatim):** Ensure work software, booking systems, entry systems and shared devices work with the worker's assistive technology. Offer screen readers, magnification, speech input, captions, hearing support, alternative keyboards or other tools according to individual need. Offer an authorised way to restore needed settings without exposing personal profiles or data to the next user. A physical review does not establish the accessibility of a booking, entry or work software journey; check the actual relevant interface separately.

**Guide section:** [AW-13: Accessible work technology and shared settings](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings).

**Intended outcome:** People can use the relevant digital systems and assistive technology and restore necessary settings without exposing private information.

**Barrier and design/operation coverage:** A step-free room can still be inaccessible if its booking or entry interface fails with a screen reader, or a shared device resets necessary settings. A previous user's profile may expose personal information. Identify complete software and equipment tasks, including booking, entry, sign-in, shared devices and work tools. Test actual interfaces with relevant assistive technology, configuration and recovery paths. Provide appropriate tools such as speech input, magnification, screen readers, captions, hearing support or alternative keyboards according to individual preferences. Provide an authorised way to restore settings without disclosing profiles. Do not treat digital or physical checks as interchangeable.

**Evaluation:** Run representative complete tasks including authentication, booking, configuration and recovery; capture versions, AT and conditions. Use applicable digital QA checks, but assess actual task success, control, effort and privacy separately.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests. For relevant web interface work, use [Keyboard-T01](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#keyboard-t01-keyboard-operation) and [AUTO-08](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#auto-08-component-names-and-aria) within their stated scope; record actual task and AT evidence separately.

**Related AW:** [AW-04](Inclusive_Workplace_Design_Guide.md#aw-04-consistent-names-and-current-wayfinding), [AW-06](Inclusive_Workplace_Design_Guide.md#aw-06-usable-door-and-lift-controls-and-clear-routes), [AW-08](Inclusive_Workplace_Design_Guide.md#aw-08-quieter-routes-and-equivalent-security-access), [AW-10](Inclusive_Workplace_Design_Guide.md#aw-10-choice-of-usable-work-positions), [AW-11](Inclusive_Workplace_Design_Guide.md#aw-11-display-screen-workstation-assessment), [AW-14](Inclusive_Workplace_Design_Guide.md#aw-14-meeting-and-hybrid-participation), [AW-17](Inclusive_Workplace_Design_Guide.md#aw-17-confidential-adjustments-and-review), [AW-21](Inclusive_Workplace_Design_Guide.md#aw-21-rechecking-after-changes).

**Supporting Double-FW resources:** [Accessibility QA plan](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#recording-results) — Keyboard-T01, AUTO-08 and recording results: scoped web interface checks. [HR system-barrier workflow](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/workflows/system-barriers.md#1-capture-the-barrier) — Capture, interim access, route responsibility, investigate, repair and verify. [Inclusive chatbot interfaces](https://github.com/Double-FW/Accessible-Chatbots/blob/main/Inclusive_Chatbot_Interface_Reference.md#input-cognition-and-recovery) — Input, cognition and recovery; evidence/testing: optional conversational information service only.

**Permitted references:** No additional external source needed for this entry; use applicable primary-source routes and competent input in context.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-14: Meeting and hybrid participation

**Source:** [AW-14 — 3. The work area and shared facilities](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L42) (P/N/C).

**Original prompt (verbatim):** Make meeting rooms usable: accessible route and seating choice, wheelchair space within the group, controllable lighting, audible and visible participation, working hearing support where provided, and hybrid technology that supports captions and remote participation. Share agendas and materials in accessible formats ahead of time; describe meaningful visuals and give speakers time to contribute.

**Guide section:** [AW-14: Meeting and hybrid participation](Inclusive_Workplace_Design_Guide.md#aw-14-meeting-and-hybrid-participation).

**Intended outcome:** People can reach, use and contribute to a meeting in their chosen relevant mode, with accessible room layout, communication and materials.

**Barrier and design/operation coverage:** A room may allow entry but offer wheelchair space away from the group, poor sightlines, failed hearing support or a remote feed that cannot accept contributions. Inaccessible slides or rushed turn-taking can exclude participation. Check arrival, circulation, seating choice and space within the group, light controls, acoustics and communication visibility. Verify actual hearing support where provided and hybrid technology with captions and participation methods relevant to the attendees. Send accessible agendas/materials in advance, describe essential visuals and allow contribution time. Coordinate room design, configured platform, actual furniture and organiser practice; recheck changed setups.

**Evaluation:** Check the configured room and platform with representative meeting activities, communication preferences and materials; record what participants could receive and contribute, support quality and untested modes. No single feature proves participation.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests. For relevant web interface work, use [Keyboard-T01](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#keyboard-t01-keyboard-operation) and [AUTO-08](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#auto-08-component-names-and-aria) within their stated scope; record actual task and AT evidence separately.

**Related AW:** [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-12](Inclusive_Workplace_Design_Guide.md#aw-12-lighting-acoustics-and-control-of-distraction), [AW-13](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings), [AW-15](Inclusive_Workplace_Design_Guide.md#aw-15-usable-welfare-and-shared-amenities), [AW-18](Inclusive_Workplace_Design_Guide.md#aw-18-accessible-induction-instructions-and-feedback), [AW-19](Inclusive_Workplace_Design_Guide.md#aw-19-inclusive-emergency-arrangements).

**Supporting Double-FW resources:** [Corporate event lifecycle](https://github.com/Double-FW/Inclusive-Corporate-Events/blob/main/Disabled-Attendee-Corporate-Event-Lifecycle.md#lc-04-arrival-orientation-and-joining) — LC-00–LC-06, especially LC-03–LC-05: venue configuration, visitor journeys, communication and participation. [HR meetings and collaboration](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/checklists/meetings.md) — Meeting preparation, contribution, hybrid access and follow-up. [HR communication and collaboration](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/04-communication.md#more-than-one-way-to-contribute) — Communication choice, Deaf/hearing access, clarity and shared spaces. [Accessible audiovisual production](https://github.com/Double-FW/Accessible-Film-TV-and-Video-Content-Production-Management/blob/main/Accessible_TV_Content_Guidance_for_Production_Teams.md#1-subtitles-and-captions-for-deaf-and-hard-of-hearing-audiences) — Sections 1–4, 6–8: captions, essential visuals, sign-language access, cognition and assessment; transferable to workplace media, not safety standards.

**Permitted references:** [PAS 6463:2022 Design for the mind](https://www.bsigroup.com/en-GB/insights-and-media/insights/brochures/pas-6463-design-for-the-mind-neurodiversity-and-the-built-environment/) — Publication/overview page only; full standard not assessed. [BS 8300-2 Buildings code of practice](https://knowledge.bsigroup.com/products/design-of-an-accessible-and-inclusive-built-environment-buildings-code-of-practice) — Catalogue page only; full standard not assessed.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-15: Usable welfare and shared amenities

**Source:** [AW-15 — 3. The work area and shared facilities](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L43) (P/N/C).

**Original prompt (verbatim):** Check kitchens, drinking water, rest spaces, lockers and toilets as part of the work journey. Put essential items within usable reach; provide easy-grip controls, legible labels and enough manoeuvring room. Keep accessible toilets available, clean and free of storage. Check transfer arrangements and any emergency assistance equipment against applicable guidance and users' needs. [HSE guidance on welfare facilities](https://www.hse.gov.uk/simple-health-safety/workplace-facilities/health-safety.htm) includes provision suitable for disabled workers.

**Guide section:** [AW-15: Usable welfare and shared amenities](Inclusive_Workplace_Design_Guide.md#aw-15-usable-welfare-and-shared-amenities).

**Intended outcome:** People can access and use necessary welfare facilities with dignity in the course of a normal workday.

**Barrier and design/operation coverage:** A toilet nominally labelled accessible is used for storage; essential kitchen items are beyond reach or a locker requires difficult grip. The person may restrict breaks or need avoidable assistance. Review kitchens, water, rest areas, lockers and toilets as complete tasks. Arrange usable reach, controls, labels and manoeuvring; keep facilities available, clean and free of storage. Ask competent professionals to assess transfer arrangements and emergency assistance equipment in context. Plan cleaning, replenishment and maintenance to preserve access. Consider visitor and contractor use as well as staff.

**Evaluation:** Inspect the journey and actual facility availability, reachable items and controls; competent assessment for transfer/emergency equipment. Record occupancy conditions and limitations; never request a demonstration of an unsafe transfer.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-10](Inclusive_Workplace_Design_Guide.md#aw-10-choice-of-usable-work-positions), [AW-14](Inclusive_Workplace_Design_Guide.md#aw-14-meeting-and-hybrid-participation), [AW-16](Inclusive_Workplace_Design_Guide.md#aw-16-low-stimulation-space-and-working-choices), [AW-19](Inclusive_Workplace_Design_Guide.md#aw-19-inclusive-emergency-arrangements).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [Corporate event lifecycle](https://github.com/Double-FW/Inclusive-Corporate-Events/blob/main/Disabled-Attendee-Corporate-Event-Lifecycle.md#lc-04-arrival-orientation-and-joining) — LC-00–LC-06, especially LC-03–LC-05: venue configuration, visitor journeys, communication and participation.

**Permitted references:** [Workplace facilities](https://www.hse.gov.uk/simple-health-safety/workplace-facilities/health-safety.htm) — Welfare and workplace provision; verify applicable requirements. [Approved Document M, Volume 2](https://www.gov.uk/government/publications/access-to-and-use-of-buildings-approved-document-m) — Publication page, updated 1 October 2024; relevant England building work, not an existing workplace assessment. [BS 8300-2 Buildings code of practice](https://knowledge.bsigroup.com/products/design-of-an-accessible-and-inclusive-built-environment-buildings-code-of-practice) — Catalogue page only; full standard not assessed.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-16: Low-stimulation space and working choices

**Source:** [AW-16 — 3. The work area and shared facilities](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L44) (C).

**Original prompt (verbatim):** Offer a genuinely low-stimulation break or recovery space and clear expectations for its use. Give workers choices about desk location, collaboration, focus time and breaks where the work permits. Do not assume a quiet room is an appropriate adjustment for everyone.

**Guide section:** [AW-16: Low-stimulation space and working choices](Inclusive_Workplace_Design_Guide.md#aw-16-low-stimulation-space-and-working-choices).

**Intended outcome:** People have meaningful options for focus, recovery, breaks and collaboration where work permits.

**Barrier and design/operation coverage:** A designated quiet room may be near noisy equipment, used for calls or unavailable; workers may have to publicly explain why they need a break, creating avoidable pressure. Provide a genuinely low-stimulation space with clear, respectful arrangements for use. Explore predictable desk location, alternative focus and collaboration spaces, breaks and safe cover with the person and manager. Assess the route and actual use of the space, not just its label. Keep options flexible and do not assume everyone wants a quiet room.

**Evaluation:** Check the room during expected use periods, access route and real availability, and seek voluntary feedback on options and impact of breaks. Record conditions and any untested contexts; do not equate quietness with satisfaction.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-03](Inclusive_Workplace_Design_Guide.md#aw-03-sensory-information-and-predictable-reception), [AW-10](Inclusive_Workplace_Design_Guide.md#aw-10-choice-of-usable-work-positions), [AW-12](Inclusive_Workplace_Design_Guide.md#aw-12-lighting-acoustics-and-control-of-distraction), [AW-15](Inclusive_Workplace_Design_Guide.md#aw-15-usable-welfare-and-shared-amenities), [AW-17](Inclusive_Workplace_Design_Guide.md#aw-17-confidential-adjustments-and-review).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [HR adjustment workflow](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/workflows/adjustments.md#1-receive-and-acknowledge) — W1: receive, interim access, explore, decide, verify, reopen.

**Permitted references:** [PAS 6463:2022 Design for the mind](https://www.bsigroup.com/en-GB/insights-and-media/insights/brochures/pas-6463-design-for-the-mind-neurodiversity-and-the-built-environment/) — Publication/overview page only; full standard not assessed. [Adjustments for neurodiversity](https://www.acas.org.uk/reasonable-adjustments/adjustments-for-neurodiversity) — Examples and individual support; not a fixed needs profile.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

## 4. Support, emergency arrangements and review

### AW-17: Confidential adjustments and review

**Source:** [AW-17 — 4. Support, emergency arrangements and review](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L48) (P/N/C).

**Original prompt (verbatim):** Give people a simple, confidential route to request and review adjustments. Discuss barriers and preferred solutions with the person, agree who will act and when, and check that the adjustment works in real tasks. Include temporary and fluctuating needs, contractors and visitors as appropriate. Do not make a diagnosis or public disclosure a routine condition of discussing access. [Acas guidance](https://www.acas.org.uk/reasonable-adjustments/adjustments-for-neurodiversity) gives examples for neurodivergent workers.

**Guide section:** [AW-17: Confidential adjustments and review](Inclusive_Workplace_Design_Guide.md#aw-17-confidential-adjustments-and-review).

**Intended outcome:** People can request, agree and have effective support reviewed without unnecessary disclosure.

**Barrier and design/operation coverage:** A form requiring a diagnosis before discussing a barrier can deter requests; an agreed change can stall because the manager cannot authorise building or technology work. Offer accessible and confidential request routes; acknowledge reports and ask about the actual task, barrier and preferences. Agree who coordinates and who controls delivery, interim access, next update, decision and verification. Include temporary/fluctuating needs and contractors or visitors where appropriate. Share only necessary information with authorised people. Do not delay practical support for non-essential administration.

**Evaluation:** Review acknowledgement, actual decision, delivery, task access and accessible challenge route in the restricted record. Distinguish an agreed proposal from verified effectiveness; record timing, ongoing support and review trigger.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-10](Inclusive_Workplace_Design_Guide.md#aw-10-choice-of-usable-work-positions), [AW-11](Inclusive_Workplace_Design_Guide.md#aw-11-display-screen-workstation-assessment), [AW-13](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings), [AW-16](Inclusive_Workplace_Design_Guide.md#aw-16-low-stimulation-space-and-working-choices), [AW-18](Inclusive_Workplace_Design_Guide.md#aw-18-accessible-induction-instructions-and-feedback), [AW-21](Inclusive_Workplace_Design_Guide.md#aw-21-rechecking-after-changes).

**Supporting Double-FW resources:** [HR adjustment workflow](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/workflows/adjustments.md#1-receive-and-acknowledge) — W1: receive, interim access, explore, decide, verify, reopen. [Ethical and inclusive disability data](https://github.com/Double-FW/Data_Ethics_and_Disability/blob/main/Ethical%20and%20Inclusive%20Use%20of%20Data%20Relating%20to%20Disabled%20People.md#collect-what-is-necessary) — Core ethical principles, data collection, surveillance and governance: privacy, participation and minimisation. [Accessibility in the employee lifecycle](https://github.com/Double-FW/Disabled-Employee-Lifecycle/blob/main/Accessibility%20in%20the%20Employee%20Lifecycle.md#applying-the-framework-and-reviewing-transitions) — Phases 2–6, transitions and manager capability: continuity of access through work and changes.

**Permitted references:** [Reasonable adjustments](https://www.acas.org.uk/reasonable-adjustments) — Practical guidance route; individual entitlement and decisions not established. [Adjustments for neurodiversity](https://www.acas.org.uk/reasonable-adjustments/adjustments-for-neurodiversity) — Examples and individual support; not a fixed needs profile. [Reasonable adjustments for disabled workers](https://www.gov.uk/reasonable-adjustments-for-disabled-workers) — Official summary of reasonable adjustments; not legal advice on an individual case.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-18: Accessible induction, instructions and feedback

**Source:** [AW-18 — 4. Support, emergency arrangements and review](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L49) (P/N/C).

**Original prompt (verbatim):** Make induction, safety instructions, policies, meeting invitations and feedback channels available in accessible formats. Explain unfamiliar spaces and equipment through orientation where wanted; train managers, reception and facilities staff to respond to requests without requiring public disclosure.

**Guide section:** [AW-18: Accessible induction, instructions and feedback](Inclusive_Workplace_Design_Guide.md#aw-18-accessible-induction-instructions-and-feedback).

**Intended outcome:** People can understand the workspace, necessary instructions and available support, and communicate feedback in a usable way.

**Barrier and design/operation coverage:** A scanned safety notice, inaccessible meeting invitation or spoken-only induction leaves people without essential information. Untrained reception staff may ask for personal details publicly. Create accessible induction, safety information, policies, invitations and feedback channels; check document and alternative formats for the intended activity. Offer orientation to unfamiliar equipment and spaces where wanted. Train reception, facilities and managers on usable request routes and privacy. For recorded instructions, provide appropriate captioning and description of essential visual information; review actual content and delivery.

**Evaluation:** Test finding, reading and understanding actual instructions and submitting feedback; check relevant video and document features and chosen orientation. Record version, audience/tasks, outcomes and unresolved comprehension or delivery issues.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests. For relevant web interface work, use [Keyboard-T01](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#keyboard-t01-keyboard-operation) and [AUTO-08](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#auto-08-component-names-and-aria) within their stated scope; record actual task and AT evidence separately.

**Related AW:** [AW-01](Inclusive_Workplace_Design_Guide.md#aw-01-pre-arrival-information), [AW-02](Inclusive_Workplace_Design_Guide.md#aw-02-maps-signs-and-orientation), [AW-03](Inclusive_Workplace_Design_Guide.md#aw-03-sensory-information-and-predictable-reception), [AW-14](Inclusive_Workplace_Design_Guide.md#aw-14-meeting-and-hybrid-participation), [AW-17](Inclusive_Workplace_Design_Guide.md#aw-17-confidential-adjustments-and-review), [AW-19](Inclusive_Workplace_Design_Guide.md#aw-19-inclusive-emergency-arrangements).

**Supporting Double-FW resources:** [Accessible documentation design](https://github.com/Double-FW/Accessible_Digital_and_Printed_Documents/blob/main/Accessible_documentation_design.md#1-define-the-reading-experience) — Sections 1–5, 7 and 10: reading tasks, structure, text alternatives and delivered-format verification. [Email accessibility](https://github.com/Double-FW/Accessible-Email-Design/blob/main/Email_Accessibility.md#3-logical-reading-order) — Sections 3–8, 11, 15–16: readable structure, alternatives, links and pre-send checks. [Accessible audiovisual production](https://github.com/Double-FW/Accessible-Film-TV-and-Video-Content-Production-Management/blob/main/Accessible_TV_Content_Guidance_for_Production_Teams.md#1-subtitles-and-captions-for-deaf-and-hard-of-hearing-audiences) — Sections 1–4, 6–8: captions, essential visuals, sign-language access, cognition and assessment; transferable to workplace media, not safety standards. [HR communication and collaboration](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/04-communication.md#more-than-one-way-to-contribute) — Communication choice, Deaf/hearing access, clarity and shared spaces. [Accessibility in the employee lifecycle](https://github.com/Double-FW/Disabled-Employee-Lifecycle/blob/main/Accessibility%20in%20the%20Employee%20Lifecycle.md#applying-the-framework-and-reviewing-transitions) — Phases 2–6, transitions and manager capability: continuity of access through work and changes.

**Permitted references:** No additional external source needed for this entry; use applicable primary-source routes and competent input in context.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-19: Inclusive emergency arrangements

**Source:** [AW-19 — 4. Support, emergency arrangements and review](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L50) (P/N/C).

**Original prompt (verbatim):** Plan evacuation for everyone likely to use the premises, including people who cannot use stairs, hear an alarm or follow a visually indicated route. Agree individual arrangements where needed, provide appropriate audible, visual or vibrating alerts, maintain refuges and equipment where specified, and use appropriate competent arrangements for practice. Do not ask someone to attempt an unsafe route or transfer to prove a barrier. Never treat a refuge as the entire evacuation plan. Confirm arrangements with the responsible fire-safety lead and see the [government's means-of-escape guidance](https://www.gov.uk/government/publications/fire-safety-risk-assessment-means-of-escape-for-disabled-people/fire-safety-risk-assessment-means-of-escape-for-disabled-people-accessible-version).

**Guide section:** [AW-19: Inclusive emergency arrangements](Inclusive_Workplace_Design_Guide.md#aw-19-inclusive-emergency-arrangements).

**Intended outcome:** Everyone likely to use the premises is included in competent emergency planning and can receive appropriate alerts and support.

**Barrier and design/operation coverage:** A normal step-free route does not establish emergency escape. People may not receive a sound-only alert, be able to use stairs, or interpret visual signage. A refuge without a complete arrangement does not establish safe evacuation. Route decisions to the responsible competent fire and safety professionals. Identify actual premises, occupants including visitors, operating hours, relevant access needs and communication modes. Agree individual arrangements where needed, appropriate alerts and maintenance of specified refuges/equipment; integrate physical and operational plans. Use competent arrangements for any practice; never stage unsafe attempts to prove a barrier. Keep arrangements current and communicate them accessibly.

**Evaluation:** Review actual approved arrangements, inspection/maintenance evidence, alert and communication provisions, and competent practice evidence where appropriate. Record scope and uncertainties. Do not conduct hazardous trials; neither satisfaction nor a normal route pass proves safety.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-06](Inclusive_Workplace_Design_Guide.md#aw-06-usable-door-and-lift-controls-and-clear-routes), [AW-07](Inclusive_Workplace_Design_Guide.md#aw-07-identifiable-hazards-and-decision-points), [AW-08](Inclusive_Workplace_Design_Guide.md#aw-08-quieter-routes-and-equivalent-security-access), [AW-14](Inclusive_Workplace_Design_Guide.md#aw-14-meeting-and-hybrid-participation), [AW-15](Inclusive_Workplace_Design_Guide.md#aw-15-usable-welfare-and-shared-amenities), [AW-18](Inclusive_Workplace_Design_Guide.md#aw-18-accessible-induction-instructions-and-feedback), [AW-20](Inclusive_Workplace_Design_Guide.md#aw-20-connected-proportionate-workplace-review).

**Supporting Double-FW resources:** [Corporate event lifecycle](https://github.com/Double-FW/Inclusive-Corporate-Events/blob/main/Disabled-Attendee-Corporate-Event-Lifecycle.md#lc-04-arrival-orientation-and-joining) — LC-00–LC-06, especially LC-03–LC-05: venue configuration, visitor journeys, communication and participation. [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change.

**Permitted references:** [Fire safety risk assessment: means of escape for disabled people](https://www.gov.uk/government/publications/fire-safety-risk-assessment-means-of-escape-for-disabled-people/fire-safety-risk-assessment-means-of-escape-for-disabled-people-accessible-version) — Official accessible guide; not a premises-specific strategy or specialist sign-off. [Employers' duties in protecting disabled people at work](https://www.hse.gov.uk/disability/employers-duties/index.htm) — Overview of employer health, safety and welfare duties; applicability requires actual context.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-20: Connected, proportionate workplace review

**Source:** [AW-20 — 4. Support, emergency arrangements and review](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L51) (P/N/C).

**Original prompt (verbatim):** Plan safe, proportionate review of the connected workday journey with disabled and neurodivergent workers, including arrival, desk work, meetings, breaks, toilets, relevant technology failure and leaving. A full-shift trial is not automatically required; use representative tasks, reports and safe walkthroughs as appropriate, marking untested conditions and cumulative-burden assumptions. Involve people with different mobility, vision, hearing, communication and sensory experiences. Record evidence and barriers, with agreed owners/dates or explicit unassigned fields; confirm fixes with the people affected and compensate lived-experience contributors where appropriate.

**Guide section:** [AW-20: Connected, proportionate workplace review](Inclusive_Workplace_Design_Guide.md#aw-20-connected-proportionate-workplace-review).

**Intended outcome:** A review reveals how access works across meaningful activities and conditions, including cumulative barriers, without unsafe participation.

**Barrier and design/operation coverage:** A sequence of isolated pass results may hide a long, effortful workday: repeated route changes, setup, difficult meetings and unavailable welfare may combine. A full-shift trial may be burdensome or unsafe. Plan representative journeys with diverse, voluntary lived-experience input, including arrival, work, meetings, breaks, toilets, relevant technology failure and leaving. Use reports, safe walkthroughs, specialist inspection and task review proportionately; record what was and was not checked and cumulative-burden assumptions. Compensate contributors where appropriate and protect privacy. Agree delivery roles and dates only when confirmed, verify changes with affected people.

**Evaluation:** Record activity, evidence kind, reference/date/limits, conditions, task outcome and if relevant effort, privacy and choice. Keep untested contexts unknown; do not infer feelings or compliance from success. Compare post-change evidence and note remaining limitations.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests.

**Related AW:** [AW-01](Inclusive_Workplace_Design_Guide.md#aw-01-pre-arrival-information), [AW-05](Inclusive_Workplace_Design_Guide.md#aw-05-continuous-usable-step-free-routes), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-11](Inclusive_Workplace_Design_Guide.md#aw-11-display-screen-workstation-assessment), [AW-13](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings), [AW-14](Inclusive_Workplace_Design_Guide.md#aw-14-meeting-and-hybrid-participation), [AW-15](Inclusive_Workplace_Design_Guide.md#aw-15-usable-welfare-and-shared-amenities), [AW-17](Inclusive_Workplace_Design_Guide.md#aw-17-confidential-adjustments-and-review), [AW-19](Inclusive_Workplace_Design_Guide.md#aw-19-inclusive-emergency-arrangements), [AW-21](Inclusive_Workplace_Design_Guide.md#aw-21-rechecking-after-changes).

**Supporting Double-FW resources:** [Employee services runbook](https://github.com/Double-FW/Accessibility_Programme_Runbooks/blob/main/runbooks/employee-services.md#e02--route-systemic-barriers-and-confidential-support) — E01–E06: dependencies, systemic repair and confidential support, baseline, delivery and review. [Ethical and inclusive disability data](https://github.com/Double-FW/Data_Ethics_and_Disability/blob/main/Ethical%20and%20Inclusive%20Use%20of%20Data%20Relating%20to%20Disabled%20People.md#collect-what-is-necessary) — Core ethical principles, data collection, surveillance and governance: privacy, participation and minimisation. [Accessibility and inclusive experience principles](https://github.com/Double-FW/The-Little-Book-of-Accessibility/blob/main/Knowledge%20Base%20Documents/Principles.md#1-pour--satisfaction-access-and-outcomes) — Sections 1–4: experience outcomes, cognitive effort and emotional lenses. [Accessibility in the employee lifecycle](https://github.com/Double-FW/Disabled-Employee-Lifecycle/blob/main/Accessibility%20in%20the%20Employee%20Lifecycle.md#applying-the-framework-and-reviewing-transitions) — Phases 2–6, transitions and manager capability: continuity of access through work and changes.

**Permitted references:** No additional external source needed for this entry; use applicable primary-source routes and competent input in context.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

### AW-21: Rechecking after changes

**Source:** [AW-21 — 4. Support, emergency arrangements and review](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/Accessible_Workspaces_Design_Checklist.md#L52) (P/N/C).

**Original prompt (verbatim):** Recheck after refurbishment, a move, a new booking or security system, a change of role or a report of a barrier. Do not delay an employer's reasonable adjustment while exploring [Access to Work](https://www.gov.uk/government/publications/access-to-work-guide-for-employers/access-to-work-factsheet-for-employers); that scheme may support needs beyond the employer's duty.

**Guide section:** [AW-21: Rechecking after changes](Inclusive_Workplace_Design_Guide.md#aw-21-rechecking-after-changes).

**Intended outcome:** Access remains effective through workplace, technology, role and individual changes.

**Barrier and design/operation coverage:** A move, refurbishment or new booking system can invalidate previously working arrangements. Funding discussions may delay support and a closed ticket may conceal a recurring barrier. Set review triggers for refurbishment, relocation, layout, role, booking or security changes and reported barriers. Consider task, route, hardware and support dependencies before removing an existing arrangement. Maintain interim access and private coordination while investigating. Reverify after a change with affected people and appropriate specialists. Consider Access to Work where relevant, without treating it as a substitute for employer responsibilities or delaying reasonable adjustments.

**Evaluation:** Record trigger, previous evidence, changed conditions, interim plan, decisions, verification and remaining work. Reopen findings when effectiveness changes. Consider grant scheme scope through current guidance; do not infer eligibility.

**Tests:** [test_all_twenty_one_full_items_retain_context_tags_and_offsets](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L147) and [test_schema_rejects_invented_pass_without_evidence](https://github.com/Double-FW/Accessible-Workspaces-Checklist/blob/9ad012e9a3ead586b1a3a9dcbd07be1d0fe8b7e5/tests/test_workspace_huggingface.py#L170) are suite-wide integrity checks, not site tests. For relevant web interface work, use [Keyboard-T01](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#keyboard-t01-keyboard-operation) and [AUTO-08](https://github.com/Double-FW/QA_Accessibility_Testing/blob/main/Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md#auto-08-component-names-and-aria) within their stated scope; record actual task and AT evidence separately.

**Related AW:** [AW-04](Inclusive_Workplace_Design_Guide.md#aw-04-consistent-names-and-current-wayfinding), [AW-09](Inclusive_Workplace_Design_Guide.md#aw-09-route-reliability-during-normal-operations), [AW-11](Inclusive_Workplace_Design_Guide.md#aw-11-display-screen-workstation-assessment), [AW-13](Inclusive_Workplace_Design_Guide.md#aw-13-accessible-work-technology-and-shared-settings), [AW-17](Inclusive_Workplace_Design_Guide.md#aw-17-confidential-adjustments-and-review), [AW-20](Inclusive_Workplace_Design_Guide.md#aw-20-connected-proportionate-workplace-review).

**Supporting Double-FW resources:** [HR work design and environments](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/docs/05-work-design.md#physical-and-sensory-access) — IE-WRK-001–003: work patterns, physical and sensory access, change. [HR adjustment workflow](https://github.com/Double-FW/Inclusion-for-Managers-and-HR-Systems/blob/main/workflows/adjustments.md#1-receive-and-acknowledge) — W1: receive, interim access, explore, decide, verify, reopen. [Employee services runbook](https://github.com/Double-FW/Accessibility_Programme_Runbooks/blob/main/runbooks/employee-services.md#e02--route-systemic-barriers-and-confidential-support) — E01–E06: dependencies, systemic repair and confidential support, baseline, delivery and review. [Accessibility in the employee lifecycle](https://github.com/Double-FW/Disabled-Employee-Lifecycle/blob/main/Accessibility%20in%20the%20Employee%20Lifecycle.md#applying-the-framework-and-reviewing-transitions) — Phases 2–6, transitions and manager capability: continuity of access through work and changes.

**Permitted references:** [Access to Work factsheet for employers](https://www.gov.uk/government/publications/access-to-work-guide-for-employers/access-to-work-factsheet-for-employers) — Updated 7 October 2025; scheme information for England, Scotland and Wales, not a grant decision. [Reasonable adjustments](https://www.acas.org.uk/reasonable-adjustments) — Practical guidance route; individual entitlement and decisions not established.

**Gap:** No direct item-specific executable workplace assessment or observed site evidence. The evaluation approach is proposed and requires real project context, scope and appropriate expertise; preserve any remaining unknowns.

## Cross-guide boundaries and traceability conventions

Physical and operational workplace requirements remain owned by the AW checklist. Employee lifecycle, HR support and event requirements retain their respective source IDs and scope. A reference to a companion source is not an additional AW item or evidence of completed work. Digital QA results use their own statuses and cannot be silently converted to an AW pass. All external links in the guide come from the primary repository; the source register states the breadth of the actual checks.

The exact primary source, original prompts, supporting-document revisions and evidence boundaries are also recorded in the main guide. Preserve the original project licence and permission notice when reusing substantial material.

## Source licence notice

MIT License

Copyright (c) 2026 Double FW Ltd

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
