# Rotation controls depend on zoom

- **Severity:** 4 – Catastrophic
- **Heuristics violated:** Visibility of System Status; User Control and Freedom
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859801826)

## Description

Rotation handles or connection points are not consistently visible and depend on the user's zoom level. A valid rotation operation can therefore appear unavailable simply because the viewport is at the wrong scale, without explaining why. A junior user is unlikely to discover that zooming changes whether rotation is possible. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Evidence

Biggest concerns and Big UX Problem? Placement and rotation; “Handles for rotation don't show up depending on how far it is zoomed.” [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Recommendation

Source recommendation: Keep rotation handles available across practical zoom levels or provide a persistent rotation control. If a minimum zoom is technically required, clearly communicate that state rather than silently hiding the control.

## Key Gaps / Dependencies

Not provided
