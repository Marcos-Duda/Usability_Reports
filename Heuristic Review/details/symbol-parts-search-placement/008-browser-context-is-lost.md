# Browser context is lost

- **Severity:** 3 Major
- **Heuristics violated:** #1 Visibility of system status / User Control and Freedom
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691790939553)

## Description

Selecting equipment unexpectedly changes the Catalog Browser context, causing users to lose their position and previously visible results.

## Evidence

Catalog browsing: selecting equipment automatically changes the Catalog Browser to the item's folder and other equipment disappears. [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_084558-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Decouple selection from navigation. Preserve the current browser location and provide an explicit Go to folder action if needed.

## Key Gaps / Dependencies

Not provided
