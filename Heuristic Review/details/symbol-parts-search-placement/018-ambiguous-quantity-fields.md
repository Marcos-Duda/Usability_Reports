# Ambiguous quantity fields

- **Severity:** 3 Major
- **Heuristics violated:** Match between the system and the real world; Visibility of system status; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691797854649)

## Description

“Quantity” and “Added on file” appear during placement without explaining what they count or control. The visible quantity does not appear to update when the user places multiple instances, making it unsafe to rely on for equipment counts or placement progress.

## Evidence

Field inspection and placement test: “I don’t know what these fields mean,” “If I put two, what does that mean?” and later, “I can place as many as I want, and that does not change.” [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_110509-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Rename each value to describe its scope, such as Quantity to place and Instances in active model. Add help text and update counts immediately after placement. Remove fields from this workflow if they do not affect placement.

## Key Gaps / Dependencies

Not provided
