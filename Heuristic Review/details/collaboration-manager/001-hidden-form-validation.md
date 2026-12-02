# Hidden form validation

- **Severity:** 3 – Major
- **Heuristics violated:** Visibility of system status; Error prevention; Match between system and the real world
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691853004196)

## Description

After entering a new work-order name, the OK button remains unavailable until the user moves focus to another field. A junior designer may believe the entered value is invalid or the application has not registered it, creating hesitation and repeated input attempts during a core workflow.

## Evidence

New Work Order creation: “You can't just write new work order and press OK. You have to move to the other field.” Shared screen 1. [SHAREDSCREEN:1] [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_090538-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Validate the field as the user types or immediately after a valid value is entered. Enable OK as soon as all required inputs are valid, and show inline validation explaining any remaining requirement.

## Key Gaps / Dependencies

Not provided
