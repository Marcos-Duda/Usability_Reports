# Disabled quantity unexplained

- **Severity:** 2 - Minor
- **Heuristics violated:** Help and documentation; Visibility of system status
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

The Primary Part Number Quantity control appears disabled without explaining why or under what conditions it becomes editable. Users may treat this as a defect or may not understand whether primary-part quantity is fixed by a business rule.

## Evidence

Parts Dialog / Symbol Attributes screenshots; annotation questioning why the quantity is disabled because it may require entering anything other than the default value. [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Show the current quantity even when read-only and explain the rule in helper text or a tooltip, for example: Primary-part quantity is fixed at 1. Add repeated items as additional parts. If quantities can legitimately vary, enable the field with validation and clear constraints.

## Key Gaps / Dependencies

Not provided
