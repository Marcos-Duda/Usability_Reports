# Conflicts appear too late

- **Severity:** 4 – Catastrophic
- **Heuristics violated:** Error prevention; Visibility of system status
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691856714405)

## Description

Users cannot reliably identify overlapping work before syncing. A junior designer may continue modifying an outdated area already changed by someone else, increasing the number and complexity of conflicts and potentially losing valid work during resolution.

## Evidence

PDF pp. 1, 3 and 12, notes that conflicts and newer branch changes should be visible before work begins; recording: conflict visibility is discussed only after synchronization has progressed. [2026\_08\_Co…lution.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_08_Conflict%20Resolution.pdf), [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_101604-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Add a pre-work and pre-sync conflict scan showing changed objects, affected model areas, branch owner, author, and change time. Display a persistent “newer work-order changes available” state and allow users to open or refresh the affected area before editing.

## Key Gaps / Dependencies

Not provided
