# Design hidden by dialog

- **Severity:** 2 - Minor
- **Heuristics violated:** Visibility of system status; User control and freedom
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

Opening the Parts dialog obscures the design context, making it difficult to compare the selected catalog item with the element in the model. This increases memory load and makes assignment verification harder, especially when similar devices are present.

## Evidence

Parts Dialog section; green note: “You can’t see the design when you open it.” [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Make the dialog resizable, movable, or dockable and preserve a usable model viewport. Highlight the target element while the dialog is open and provide a Zoom to selected element action.

## Key Gaps / Dependencies

Not provided
