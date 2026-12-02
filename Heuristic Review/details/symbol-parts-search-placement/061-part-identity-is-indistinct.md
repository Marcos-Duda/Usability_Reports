# Part identity is indistinct

- **Severity:** 2 - Minor
- **Heuristics violated:** Visibility of system status; Match between the system and the real world
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

The model view does not appear to clearly distinguish a part-backed object from a symbol without an assigned part. Users therefore cannot assess catalog completeness or identify placeholder symbols from the design view.

## Evidence

Placement section, selected device in the 3D view; annotation: “Do we need a clearer indicator that it’s a part and not a symbol?” [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Add a nonintrusive assignment-status indicator in selection feedback and Properties, such as Part assigned, Symbol only, or Temporary part. Provide a filter or validation view that identifies symbols missing catalog assignments.

## Key Gaps / Dependencies

Not provided
