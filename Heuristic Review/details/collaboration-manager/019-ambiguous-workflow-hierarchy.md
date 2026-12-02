# Ambiguous workflow hierarchy

- **Severity:** 3
- **Heuristics violated:** Match between system and the real world; Consistency and standards; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860505781)

## Description

The relationship among Accept, Reject, Ready for Review, Approve, and Acknowledge is unclear. These commands mix assignment acceptance, production status, and review decisions, so junior designers may select the wrong action or fail to recognize a required step.

## Evidence

PDF pp. 1, 4–5: Work Order dropdown nomenclature and hierarchy; research notes about users not realizing acknowledgment was required. [Collab Manager.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Collab%20Manager.pdf)

## Recommendation

Source recommendation: Define a linear, role-based state model, for example: Assigned → Accepted → In progress → Ready for review → Approved/Changes requested. Only expose actions valid for the user’s role and current state.

## Key Gaps / Dependencies

Not provided
