# Required first action hidden

- **Severity:** 3 - Major
- **Heuristics violated:** Recognition rather than recall; Help and documentation; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

Choosing a primary part appears to be the first action required, but the dialog does not establish this as the starting point. Users must infer the sequence from disabled controls or unsuccessful actions, creating a blocker in the core workflow.

## Evidence

Parts Dialog section; annotations: “Choosing a primary part is the first action user must take” and “This lacks guidance. It doesn’t help users understand what they need to do here.” [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Convert the dialog into a guided sequence: 1. Select or search for a primary part, 2. Add compatible/additional parts, 3. Review quantities, 4. Confirm. Focus the initial search field and use instructional empty-state content before a primary part is selected.

## Key Gaps / Dependencies

Not provided
