# View tools interrupt placement

- **Severity:** 3 Major
- **Heuristics violated:** User control and freedom; Visibility of system status
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691811734942)

## Description

Activating rotation or other view tools makes the in-progress busbar disappear and gives no clear indication that placement is suspended. Returning requires an undocumented right-click, so users may assume their work was lost and restart the command.

## Evidence

06:40–08:10, after using the viewing controls at the top of the interface.

## Recommendation

Source recommendation: Preserve the placement preview while navigating, or visibly pause the command. Provide persistent “Resume placement” and “Cancel placement” actions and restore placement automatically when view navigation ends. [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_135913-Meeting%20Recording.mp4)

## Key Gaps / Dependencies

Not provided
