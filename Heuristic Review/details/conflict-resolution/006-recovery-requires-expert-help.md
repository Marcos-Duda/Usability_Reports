# Recovery requires expert help

- **Severity:** 3 – Major
- **Heuristics violated:** Help users recognize, diagnose, and recover from errors; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691856714405)

## Description

Sync failures may require hidden logs, manual device-ID changes, application restarts, developer assistance, or other troubleshooting outside the workflow. Error messages do not reliably explain what failed, which object is affected, or how the user can recover.

## Evidence

PDF pp. 5–7 and 12, error-recovery and preflight recommendations; annotated current-state workflow on p. 10. [2026\_08\_Co…lution.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_08_Conflict%20Resolution.pdf)

## Recommendation

Source recommendation: Add preflight validation for duplicate device IDs, unsupported tag or part changes, missing access, and another sync in progress. For failures, state what happened, identify the affected object, offer guided fixes, and provide an Export diagnostics action.

## Key Gaps / Dependencies

Not provided
