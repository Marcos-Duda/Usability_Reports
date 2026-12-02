# Part assignment is not surfaced

- **Severity:** 3 - Major
- **Heuristics violated:** Visibility of system status; Consistency and standards; Recognition rather than recall
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

After placement, the Properties panel apparently does not clearly indicate that the selected object has an assigned part, and expected part attributes may not appear. This prevents users from verifying the result and creates uncertainty about whether the placement or assignment succeeded.

## Evidence

Selecting a Part before placing a symbol section, embedded recording still around 01:04; annotations: “Why there’s no indication of parts in the Properties?”, “Properties don’t show ‘Attributes’ part before placement,” and “Inconsistencies with placed Symbol.” [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Add a persistent Part information section in Properties showing assignment status, primary part number, additional parts, quantities, source, and temporary/catalog status. Keep the same section and labels before and after placement, with unavailable values explained rather than removed.

## Key Gaps / Dependencies

Not provided
