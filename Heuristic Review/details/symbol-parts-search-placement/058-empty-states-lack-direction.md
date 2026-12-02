# Empty states lack direction

- **Severity:** 2 - Minor
- **Heuristics violated:** Visibility of system status; Help users recognize, diagnose, and recover from errors
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

Empty tables display little more than “No data,” without explaining why the area is empty or what the user must do next. Users may interpret the empty state as failed loading, no available catalog data, or an application error.

## Evidence

Parts Dialog section; annotations: “‘No data’ is misleading as it looks like there’s no data to be searched. Which is not true” and “Empty states need more indication of next steps.” [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Use state-specific messages. Examples: Select a primary part to see compatible parts, Search the catalog to add another part, or No parts match your filters. Include the next available action directly in the empty state.

## Key Gaps / Dependencies

Not provided
