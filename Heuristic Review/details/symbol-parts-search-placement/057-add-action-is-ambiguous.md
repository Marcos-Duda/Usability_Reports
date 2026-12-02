# Add action is ambiguous

- **Severity:** 2 - Minor
- **Heuristics violated:** Recognition rather than recall; Consistency and standards
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

The plus button does not communicate whether it creates a new part, adds an existing catalog part, creates a temporary part, or adds a row. Because several different “add” concepts exist in this workflow, the icon alone is insufficient.

## Evidence

Parts Dialog section, top-right plus button; annotation: “+ button: What does it do? Creates a new part? Add a new part from the catalog? Not so clear for the user.” [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Replace the icon-only control with a labeled action such as Add part. If multiple outcomes are supported, open a menu with explicit options: Add from catalog and Create temporary part. Include tooltips, but do not rely on them as the primary explanation.

## Key Gaps / Dependencies

Not provided
