# Ambiguous sync completion

- **Severity:** 3 – Major
- **Heuristics violated:** Visibility of system status; Help users recognize, diagnose, and recover from errors
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691856714405)

## Description

Long-running synchronization, refresh behavior, disabled controls, and completion feedback do not clearly distinguish “finished,” “still processing,” “waiting for decisions,” and “failed.” Users may leave prematurely, retry unnecessarily, or assume unresolved conflicts were successfully applied.

## Evidence

PDF pp. 6, 10, 12 and 15; recording excerpt describing a pull that looks complete despite a conflict. [2026\_08\_Co…lution.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_08_Conflict%20Resolution.pdf), [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_101604-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Use explicit states such as Checking, Syncing, Decision required, Applying resolution, Completed, and Failed. Show progress, affected object counts, elapsed activity, and the reason any primary action is disabled.

## Key Gaps / Dependencies

Not provided
