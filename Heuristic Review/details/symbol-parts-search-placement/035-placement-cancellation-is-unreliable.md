# Placement cancellation is unreliable

- **Severity:** 4 – Catastrophic
- **Heuristics violated:** User Control and Freedom; Error Prevention; Consistency and Standards
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859801826)

## Description

Users cannot reliably cancel symbol placement. ESC reportedly does not cancel the action, while right-click normally cancels but can instead accept placement during the second placement step. For inexperienced users, an action commonly associated with exiting or cancelling may therefore commit an unintended model change. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Evidence

Placement → Keystrokes (CTRL+Z, ESC) and Big UX Problem? Placement and rotation; PDF notes that ESC does not work for cancelling and right-click can accept during the second placement step. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Recommendation

Source recommendation: Provide one predictable cancellation model throughout placement. ESC should cancel the current placement step/tool without committing geometry, and right-click should never unexpectedly switch between cancel and accept. Make the available action explicit in the placement prompt.

## Key Gaps / Dependencies

Not provided
