# Multi-selection is unclear

- **Severity:** 2 Minor
- **Heuristics violated:** Flexibility and efficiency of use; Visibility of system status; User control and freedom
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859947229)

## Description

When more than one symbol is selected, the intended behavior of the Property Editor is not evident. Users may be unable to distinguish shared values from mixed values or understand whether an edit applies to one item or every selected symbol, creating a risk of unintended bulk changes.

## Evidence

[Properties Tab.pdf](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Properties%20Tab.pdf?EntityRepresentationId=8ffb754a-afce-44b3-957b-fcb5ed24751f), page 1, annotation near the multi-selection example: “When more then one symbol is selected. Perhaps users could decide if they want to compare…” No recording timestamp was supplied. [Properties Tab.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Properties%20Tab.pdf)

## Recommendation

Source recommendation: Clearly display the number of selected symbols and label values as “Same,” “Mixed,” or “Not applicable.” Separate “Compare properties” from “Edit selected items,” and require confirmation before applying consequential property changes to multiple symbols.

## Key Gaps / Dependencies

Not provided
