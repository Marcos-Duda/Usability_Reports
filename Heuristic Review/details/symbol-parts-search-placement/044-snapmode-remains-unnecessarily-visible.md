# SnapMode remains unnecessarily visible

- **Severity:** 2 – Minor
- **Heuristics violated:** Visibility of System Status; Aesthetic and Minimalist Design
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859801826)

## Description

SnapMode apparently remains visible after the user transitions into another action. Keeping an inactive or irrelevant control present can make the current interaction state harder to understand, particularly for users who are still learning the relationship between placement and snapping tools. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Evidence

SnapMode; note states that SnapMode should hide when the user makes another action. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Recommendation

Source recommendation: Hide or clearly deactivate SnapMode when it is no longer applicable. If the snap configuration remains active globally, distinguish active snap settings from controls relevant to the current operation.

## Key Gaps / Dependencies

Not provided
