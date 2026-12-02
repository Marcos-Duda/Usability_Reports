# Unhelpful invalid-equipment message

- **Severity:** 3 Major
- **Heuristics violated:** Help users recognize, diagnose, and recover from errors; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691797854649)

## Description

“Equipment not valid for tool” states that an action failed but does not explain why the selected equipment is incompatible, which selection is required, or how to recover. A junior designer may repeatedly retry or select an inappropriate part.

## Evidence

Placement attempt: tooltip/message “Equipment not valid for tool,” followed by “Doesn’t tell me much” and “I thought I was just placing.” [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_110509-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Replace the message with a cause-and-recovery statement, for example: This part cannot be placed with the active [tool name]. Select a [supported class] or switch to [correct tool]. Filter or disable incompatible parts before selection where possible.

## Key Gaps / Dependencies

Not provided
