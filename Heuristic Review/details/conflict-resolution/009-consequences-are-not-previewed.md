# Consequences are not previewed

- **Severity:** 3 – Major
- **Heuristics violated:** Error prevention; User control and freedom
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691856714405)

## Description

Choosing or applying a resolution does not consistently show which elements and dependent relationships will change. This is especially risky for bulk actions and assembly conflicts, where a single choice can move or update several connected objects.

## Evidence

PDF pp. 4–5, 7, 12 and 17, local/batch resolution and relationship-cascade analysis. [2026\_08\_Co…lution.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_08_Conflict%20Resolution.pdf)

## Recommendation

Source recommendation: Before applying a decision, highlight every affected model element and summarize direct and cascading changes. For batch actions, state the conflict type and number of affected objects, allow exclusions, and require confirmation for high-impact changes.

## Key Gaps / Dependencies

Not provided
