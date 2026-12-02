# Missing change provenance

- **Severity:** 3 – Major
- **Heuristics violated:** Visibility of system status; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691856714405)

## Description

The interface does not consistently show who made each conflicting change, where it came from, or whether it belongs to the user branch or work order. Without provenance, a junior designer lacks the context needed to judge which engineering value is authoritative.

## Evidence

PDF pp. 1, 3, 4, 6 and 7; transcript notes that users must remember branch context and a baseline state. [2026\_08\_Co…lution.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_08_Conflict%20Resolution.pdf), [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_101604-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Show author, branch or work order, timestamp, previous value, proposed value, and optional sync comment beside every choice. Keep this information visible in both list and model-comparison views.

## Key Gaps / Dependencies

Not provided
