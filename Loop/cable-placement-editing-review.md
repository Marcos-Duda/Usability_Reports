# Cable placement and editing - Usability Heuristic Review

> This review records the supplied board findings, not a delivery commitment. NOW, NEXT, and LATER reflect the supplied numeric severity; unrated observations remain unprioritized.

Source: [Miro review frame](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691813254917). Source update date: not provided.

- **Progress:** TBD
- **Build Focus:** TBD
- **Squad:** TBD
- **ADO Theme or Epic:** TBD
- **Last Updated:** TBD

## 🎯 1. Main Goal & Target Outcome

Help junior electrical substation designers with little or no Bentley experience complete this workflow with fewer usability barriers. Exit criteria: not provided.

## 📊 2. NOW / NEXT / LATER

- **NOW:** Severity 4.
- **NEXT:** Severity 3, then Severity 2.
- **LATER:** Severity 1, then Severity 0.
- Unrated observations remain unprioritized until severity is confirmed.

### Microsoft Loop setup

1. Copy the rendered issue table into a Loop page. If it does not paste as a Loop table, create a table-based component and transfer the headers and rows into it.
2. Set up Severity as a Label column with five distinct labels: `Severity 4`, `Severity 3`, `Severity 2`, `Severity 1`, and `Severity 0`. Assign the matching label to each rated row and verify the transferred values. Unrated rows remain unlabelled until their severity is confirmed; their gaps note records this.
3. Use the table's Filter control to select the Severity column, condition, and desired label, then apply the filter.

Markdown paste alone does not guarantee a native Loop table or Label column.

| Item | Severity | Heuristics Violated | Item description | Evidence | Recommendation | Key Gaps / Dependencies | ADO |
| ---- | -------- | ------------------- | ---------------- | -------- | -------------- | ----------------------- | --- |
| Overflow options are hidden | Severity 3 | Visibility of system status; Recognition rather than recall; Flexibility and efficiency of use | On smaller monitors, additional tool settings are placed behind a kebab menu that is easy to overlook. A junior user may not realize that more settings or tools exist and may be unable to complete the workflow without prior knowledge. | Tool-settings discussion: on a small monitor, “it’s almost impossible to realise that you have more options waiting for you” and “you might just miss a tool.” [Meeting wi…Recording \| Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4) Source severity: 3 Major. Source: [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500). | Source recommendation: Make overflow explicit with a labelled More tools control, visible item count, or persistent overflow indicator. Prioritize task-critical cable settings outside the menu and test the layout at the product’s minimum supported resolution and Windows display scaling levels. | Not provided | Not provided |
| Top Assembly blocks placement | Severity 3 | Error prevention; Recognition rather than recall; Help users recognize, diagnose, and recover from errors | Cable placement is unavailable when Top Assembly is selected, but the interface apparently does not explain why or how to recover. This creates a knowledge-dependent dead end for junior users, who must know to change to Assembly before placing cables. | Selection discussion: “if you have top assembly selected, you cannot place cables” and users must know to “go to assembly and then you can place cables.” [Meeting wi…Recording \| Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4) Source severity: 3 Major. Source: [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500). | Source recommendation: Keep Place Cable available and automatically transition to the required context when safe. Otherwise, disable it with a specific explanation and one-click recovery, such as Select an assembly to place cables, followed by guided highlighting of valid assemblies. | Not provided | Not provided |
| Camera action cancels context | Severity 3 | User control and freedom; Consistency and standards; Visibility of system status | Using visual camera-rotation controls causes the cable-placement area or active placement context to be lost. Navigation therefore changes or interrupts the task state unexpectedly, forcing users to recover their placement context. | Cross-reference to the busbar workflow: “if we use any visual camera rotation options, you lose your cable placement area.” [Meeting wi…Recording \| Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4) Source severity: 3 Major. Source: [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500). | Source recommendation: Preserve the active placement command, selected assembly, candidate connection points, and in-progress route while the camera changes. If cancellation is technically necessary, warn the user before discarding the state and offer Resume cable placement or Undo. | Not provided | Not provided |
| Shortcuts conflict with AccuDraw | Severity 3 | Consistency and standards; Error prevention; Flexibility and efficiency of use | Arrow-key shortcuts reportedly do not work reliably because input is intercepted by AccuDraw or the current selection context. This makes documented controls unpredictable and may trigger an unintended operation instead of modifying cable placement. | Shortcut discussion: “these shortcuts do not work,” “it conflicts with AccuDraw,” and “keyboard arrows, shortcuts do not work.” [Meeting wi…Recording \| Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4) Source severity: 3 Major. Source: [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500). | Source recommendation: Define command-specific input priority so cable-placement shortcuts work whenever the placement tool has focus. Detect conflicts with AccuDraw, avoid assigning the same keys to concurrent actions, display the active input mode, and add conflict cases to automated and manual keyboard testing. | Not provided | Not provided |
| Cable movement is invisible | Severity 2 | Visibility of system status; Match between the system and the real world | While positioning a cable, the system apparently updates the cable without showing its route or clearly communicating what is happening. Junior designers may interpret the missing feedback as a failed command, lose track of the intended connection, or place the cable incorrectly. | Cable placement discussion: “you cannot see the cable dynamics” and “it feels like nothing is happening right now, even though the cable is moving.” [Meeting wi…Recording \| Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4) Source severity: 2 Minor. Source: [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500). | Source recommendation: Show a live, high-contrast route preview from the selected connection point to the cursor. Clearly distinguish valid, invalid, and disconnected states, and remove or change the preview when the cursor moves away from a valid connection point. | Not provided | Not provided |

## Open Questions, Proposals, and Dependencies

- Open questions: can placement be done from the catalog, and what will be present in the pilot or from Matt's branch?
- Proposals for validation: optional continuous cable-route feedback and easier selection within an assembly.

## Severity Count Summary

- Severity 4: 0
- Severity 3: 4
- Severity 2: 1
- Severity 1: 0
- Severity 0: 0
