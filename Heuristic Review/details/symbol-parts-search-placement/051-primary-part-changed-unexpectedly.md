# Primary part changed unexpectedly

- **Severity:** 4 - Catastrophic
- **Heuristics violated:** Error prevention; Visibility of system status; User control and freedom
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

Double-clicking a part appears to mark it as the Primary part. This makes a common selection gesture perform a consequential data change without clearly communicating the result or asking for confirmation. A junior designer may unintentionally assign the wrong primary part, potentially affecting downstream model data, quantities, reports, or BOM output.

## Evidence

Parts Dialog section, embedded recording clip at approximately 00:42; annotation: “Double clicking on a part will mark the part as Primary, which is unexpected/inconsistent double click behaviour.” [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Make double-click perform only a predictable navigation or selection action. Require an explicit Set as primary action, immediately show the new status, and provide Undo. If changing the primary part replaces an existing assignment, warn the user before applying the change.

## Key Gaps / Dependencies

Not provided
