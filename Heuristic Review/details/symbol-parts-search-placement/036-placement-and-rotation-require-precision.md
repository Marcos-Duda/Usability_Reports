# Placement and rotation require precision

- **Severity:** 4 – Catastrophic
- **Heuristics violated:** User Control and Freedom; Error Prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859801826)

## Description

Placement and rotation are tightly coupled and require users to be very precise. Symbols may fail to snap to the intended location or end with the wrong rotation, creating substantial error risk for novice designers who may not recognize that the resulting orientation or connection is incorrect. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Evidence

Big UX Problem? Placement and rotation; notes describe placement/rotation as frustrating because users must be precise and symbols may not snap or rotate correctly. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Recommendation

Source recommendation: Separate positioning, snapping, and orientation into clearly observable steps. Provide a strong snap preview before commitment, clearly show the resulting orientation, and allow rotation or correction without requiring the user to restart placement.

## Key Gaps / Dependencies

Not provided
