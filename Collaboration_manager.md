# Collaboration Manager Roadmap

> Draft based on the supplied research board. The reference roadmap was not accessible, so its exact structure has not yet been verified.

## Main Goals

- Make assigned work orders easy to find and open, particularly for designers unfamiliar with Bentley tools.
- Make work order and asset creation understandable and reliable.
- Give teams a clear view of work, ownership, status, and changes across assets and branches.
- Reduce friction in the Collaboration Manager without losing the context needed for conflict resolution.

## Target Outcomes

- A designer can find a newly assigned work order and open the correct design without assistance.
- A user can create an asset during work order creation, select it, and continue the workflow.
- Users can distinguish work orders, assets, workflow states, and assignments at a glance.
- Users can identify relevant changes and collaborators without relying on informal communication.
- Common workflows remain usable with large work order lists and on typical screen sizes.

## Tasks by Usability Severity

Severity reflects the research board where stated. Tasks marked as proposed need validation and prioritization; they are not confirmed usability findings.

### Severity 3: Major

- [ ] Make required-field validation visible and actionable during work order creation.
- [ ] Make workflow actions discoverable and usable in the work order toolbar.
- [ ] Clarify the meaning and entry criteria of the **New** work order state.
- [ ] Provide a clear path from a work order to its associated asset and design.
- [ ] Keep the design viewer synchronized with the selected work order.
- [ ] Allow a newly created asset to be selected and used immediately in work order creation.
- [ ] Make asset template creation and management discoverable from the asset creation workflow.

### Severity 2: Minor

- [ ] Clarify ambiguous toolbar controls with recognizable icons and accessible labels.
- [ ] Preserve identifying information when work order text is truncated; allow users to inspect full values.
- [ ] Distinguish work orders from nested assets and other entries in the table hierarchy.
- [ ] Review the viewer's footprint so it does not crowd the work order list.
- [ ] Make asset creation dialogs responsive and large enough to use on typical screens.
- [ ] Align dialog button behavior and icon treatments with product conventions.

### Severity 1: Cosmetic

- [ ] Align typography in the asset creation dialog with the product design system.

### Severity 0: No Usability Problem

- No tasks identified in the supplied findings.

### Severity 4: Catastrophic

- No tasks identified in the supplied findings.

### Proposed Improvements: Severity To Be Validated

- [ ] Investigate notifications for work order assignments, status changes, and relevant collaboration events.
- [ ] Explore a way to see who is working on a work order and quickly access their branches.
- [ ] Evaluate an asset-centered view that groups related work orders and shows their current status.
- [ ] Improve search and filtering for organizations managing large numbers of work orders.
- [ ] Validate any Collaboration Manager redesign against conflict resolution workflows.

## Open Questions

- What triggers each work order state, and when does a work order leave **New**?
- Which work order attributes and identifiers do different organizations need to see and search?
- How should work order creation, asset creation, and user assignment differ by role and organization?
- Which events require notifications, and who should receive them?
- How should branches, drawing sheets, and document versioning relate to existing organizational workflows?
