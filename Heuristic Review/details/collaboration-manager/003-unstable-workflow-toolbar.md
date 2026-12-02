# Unstable workflow toolbar

- **Severity:** 3 – Major
- **Heuristics violated:** Visibility of system status; User control and freedom; Recognition rather than recall
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691853004196)

## Description

A workflow-critical toolbar can be moved over content or closed entirely, while the next available step is not visible until the control is opened. This makes the process state difficult to understand and allows novice users to accidentally hide the primary means of progressing through the workflow.

## Evidence

Contextual toolbar review: the speaker notes that it can cover content, does not expose the next workflow option until clicked, and can be closed. [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_090538-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Place workflow actions in a persistent, non-dismissible region associated with the selected work order. Show the current state and primary next action directly, with secondary transitions in a menu. If it must be movable, provide Reset position and prevent it from obscuring essential controls.

## Key Gaps / Dependencies

Not provided
