# Hidden branch conflict state

- **Severity:** 3 – Major
- **Heuristics violated:** Visibility of system status; Recognition rather than recall
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691856714405)

## Description

Collaboration Manager does not make conflicting branches sufficiently prominent. The available status can be missed, and a branch may appear to have completed a pull while still containing conflicts. Resolving the problem also depends on finding a hidden “Resolve conflict” option.

## Evidence

Recording excerpt: “you might miss that state” and “It could also look like pull is completed, but then it has a conflict”; PDF pp. 6, 12 and 15. [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_101604-Meeting%20Recording.mp4), [2026\_08\_Co…lution.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_08_Conflict%20Resolution.pdf)

## Recommendation

Source recommendation: Introduce a mutually exclusive branch-level Conflict state with a persistent badge, conflict count, and primary Resolve conflicts action. Do not show the branch as successfully completed while unresolved conflicts remain.

## Key Gaps / Dependencies

Not provided
