# Top Assembly blocks placement

- **Severity:** 3 Major
- **Heuristics violated:** Error prevention; Recognition rather than recall; Help users recognize, diagnose, and recover from errors
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500)

## Description

Cable placement is unavailable when Top Assembly is selected, but the interface apparently does not explain why or how to recover. This creates a knowledge-dependent dead end for junior users, who must know to change to Assembly before placing cables.

## Evidence

Selection discussion: “if you have top assembly selected, you cannot place cables” and users must know to “go to assembly and then you can place cables.” [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Keep Place Cable available and automatically transition to the required context when safe. Otherwise, disable it with a specific explanation and one-click recovery, such as Select an assembly to place cables, followed by guided highlighting of valid assemblies.

## Key Gaps / Dependencies

Not provided
