# Late name validation

- **Severity:** 2
- **Heuristics violated:** Visibility of system status; Error prevention; Help users recognize, diagnose, and recover from errors
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860505781)

## Description

The New Work Order dialog does not explain prohibited special characters before submission, and its error combines duplicate and invalid-name causes. Users cannot identify what must be corrected and may repeatedly resubmit variations.

## Evidence

PDF pp. 1 and 4: generic message “A WorkOrder with this name already exists or the name provided is invalid”; note that prohibited special characters need indication. [Collab Manager.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Collab%20Manager.pdf)

## Recommendation

Source recommendation: Validate while typing, state allowed characters and length near the field, and distinguish This name already exists from Remove unsupported characters: …. Preserve all other entered values after an error.

## Key Gaps / Dependencies

Not provided
