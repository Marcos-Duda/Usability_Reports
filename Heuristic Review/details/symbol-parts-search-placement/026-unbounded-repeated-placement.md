# Unbounded repeated placement

- **Severity:** 2 Minor
- **Heuristics violated:** User control and freedom; Visibility of system status
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691797854649)

## Description

After selecting a part, the tool allows repeated placement without clearly communicating that placement mode remains active or how many instances have been created. This can produce accidental duplicates, although they appear reversible.

## Evidence

Placement test: “I can place as many as I want,” while the displayed quantity remains unchanged. [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_110509-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Show a persistent Placement mode active indicator, update the placed-instance count, provide Finish placement, and make Esc/right-click cancellation discoverable.

## Key Gaps / Dependencies

Not provided
