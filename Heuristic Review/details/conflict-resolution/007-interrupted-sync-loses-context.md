# Interrupted sync loses context

- **Severity:** 3 – Major
- **Heuristics violated:** User control and freedom; Visibility of system status
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691856714405)

## Description

When a user leaves the workflow, changes frontstage, closes the application, or reopens the design, conflict resolution becomes difficult to find again and the design may revert to an ambiguous “In Design” state. The system does not provide a clear, persistent route to resume the incomplete operation.

## Evidence

PDF p. 15, “Person didn’t finish the project sync and changed frontstages”; red post-its in current and proposed flows. [2026\_08\_Co…lution.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_08_Conflict%20Resolution.pdf)

## Recommendation

Source recommendation: Persist an Unresolved sync state at the branch and work-order levels. On reopening, show a resume banner with the conflict count, last completed step, initiating user, and explicit Resume and Cancel safely actions.

## Key Gaps / Dependencies

Not provided
