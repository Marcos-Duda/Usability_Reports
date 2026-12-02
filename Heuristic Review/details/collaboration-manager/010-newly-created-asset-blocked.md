# Newly created asset blocked

- **Severity:** 3 – Major
- **Heuristics violated:** Error prevention; User control and freedom; Visibility of system status
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691854421386)

## Description

After creating an asset, it appears in the asset-selection interface and seems selected, but the Select action is unavailable. This prevents the user from continuing through the primary workflow and creates a contradictory state: the interface shows a selection without providing the action needed to confirm it. The speaker had to reselect a workspace to recover, making this especially disruptive for junior users who may not discover the workaround.

## Evidence

Approximately 09:38:08–09:39:18: “It’s really cool that the asset is already selected,” followed by “the select button is not available” and “I have to reselect a workspace.” Shared screens 4–5. [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_093347-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Enable Select as soon as the new asset is ready. If asset provisioning is still underway, show an explicit status such as Creating iModel…, disable selection with an explanation, and automatically enable or complete the action when provisioning finishes. Preserve the selected workspace throughout the process.

## Key Gaps / Dependencies

Not provided
