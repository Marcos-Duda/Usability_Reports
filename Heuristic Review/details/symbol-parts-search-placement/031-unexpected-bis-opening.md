# Unexpected BIS opening

- **Severity:** 2 Minor
- **Heuristics violated:** Visibility of System Status; User Control and Freedom; Consistency and Standards
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859509254)

## Description

Opening Catalog Browser automatically opens BIS, introducing an additional interface or state without an explicit user request. This can make the relationship between Catalog Browser and BIS unclear and may pull inexperienced users away from the symbol-selection task.

## Evidence

Assessment board: Search and Filtering, annotation “The Catalog Browser automatically opens the BIS.” [2026\_01\_UX…gn App.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_01_UX%20Assessment%20-%20S+%20Design%20App.pdf)

## Recommendation

Source recommendation: Keep users in the current task context. If BIS is required, explain why it is opening, preserve the current search and selection, and provide a clearly labelled return path. Prefer loading required BIS content within the existing browser when technically feasible.

## Key Gaps / Dependencies

Not provided
