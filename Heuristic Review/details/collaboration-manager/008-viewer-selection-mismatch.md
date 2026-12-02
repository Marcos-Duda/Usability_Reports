# Viewer-selection mismatch

- **Severity:** 3 – Major
- **Heuristics violated:** Visibility of system status; Match between system and the real world; Consistency and standards
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691853004196)

## Description

Selecting a work order does not visibly update the viewer, and the interface does not clearly identify which work order is being displayed. Users may therefore assume they are reviewing the selected work order when the viewer is showing the active work order or another state, creating a significant risk of reviewing the wrong design context.

## Evidence

Viewer review: “It is not showing what I have selected,” “I can't visualise each work order in the viewer,” and “There is no indication this is the active work order.” [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_090538-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Synchronize table selection and viewer content. Display a persistent header such as Previewing work order: [number/name], visually distinguish Selected from Active, and provide an explicit Set as active action. If a preview cannot be generated, replace the viewer with an explanation rather than stale content.

## Key Gaps / Dependencies

Not provided
