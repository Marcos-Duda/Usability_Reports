# Camera action cancels context

- **Severity:** 3 Major
- **Heuristics violated:** User control and freedom; Consistency and standards; Visibility of system status
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500)

## Description

Using visual camera-rotation controls causes the cable-placement area or active placement context to be lost. Navigation therefore changes or interrupts the task state unexpectedly, forcing users to recover their placement context.

## Evidence

Cross-reference to the busbar workflow: “if we use any visual camera rotation options, you lose your cable placement area.” [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Preserve the active placement command, selected assembly, candidate connection points, and in-progress route while the camera changes. If cancellation is technically necessary, warn the user before discarding the state and offer Resume cable placement or Undo.

## Key Gaps / Dependencies

Not provided
