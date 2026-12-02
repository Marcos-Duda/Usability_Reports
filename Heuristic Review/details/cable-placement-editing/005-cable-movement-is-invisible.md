# Cable movement is invisible

- **Severity:** 2 Minor
- **Heuristics violated:** Visibility of system status; Match between the system and the real world
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500)

## Description

While positioning a cable, the system apparently updates the cable without showing its route or clearly communicating what is happening. Junior designers may interpret the missing feedback as a failed command, lose track of the intended connection, or place the cable incorrectly.

## Evidence

Cable placement discussion: “you cannot see the cable dynamics” and “it feels like nothing is happening right now, even though the cable is moving.” [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Show a live, high-contrast route preview from the selected connection point to the cursor. Clearly distinguish valid, invalid, and disconnected states, and remove or change the preview when the cursor moves away from a valid connection point.

## Key Gaps / Dependencies

Not provided
