# US-only date format

- **Severity:** 2
- **Heuristics violated:** Match between system and the real world; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860505781)

## Description

The New Work Order dialog uses mm/dd/yyyy, which is ambiguous for international users and does not match the globally distributed context suggested by the workflow. Misinterpreted start or end dates could affect assignment timing and review coordination.

## Evidence

PDF pp. 1–2 and 4: Start/End Date fields; note “Date format is US based.” [Collab Manager.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Collab%20Manager.pdf)

## Recommendation

Source recommendation: Localize dates according to user settings and display an unambiguous formatted value, such as 28 Nov 2026, after selection. Use a date picker and validate that the end date is not earlier than the start date.

## Key Gaps / Dependencies

Not provided
