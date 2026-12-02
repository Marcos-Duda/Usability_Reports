# Editability is unclear

- **Severity:** 3 Major
- **Heuristics violated:** Visibility of system status; Affordances and signifiers; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859947229)

## Description

Editable and read-only values appear visually similar, so users may not know which properties they can change, why another property is locked, or whether an attempted edit succeeded. This can cause repeated clicks, unnecessary troubleshooting, and incorrect assumptions about whether device, catalog, or instance data can be modified.

## Evidence

[Properties Tab.pdf](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Properties%20Tab.pdf?EntityRepresentationId=8ffb754a-afce-44b3-957b-fcb5ed24751f), page 1, “Biggest concerns” and blue annotation: “Text fields don't tell user what's editable and what's not” and “Fields that cannot be edited need to communicate.” No recording timestamp was supplied. [Properties Tab.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Properties%20Tab.pdf)

## Recommendation

Source recommendation: Give editable values a clear input treatment and render read-only values as non-input text or visibly disabled fields. Include a lock indicator and concise explanation such as “Controlled by catalog part” or “Edit in Definition Editor,” with a direct link to the appropriate editing location when possible.

## Key Gaps / Dependencies

Not provided
