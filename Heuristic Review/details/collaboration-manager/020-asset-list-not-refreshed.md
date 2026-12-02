# Asset list not refreshed

- **Severity:** 3
- **Heuristics violated:** Visibility of system status; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860505781)

## Description

After creating an asset, the Select Asset dialog does not automatically refresh. The successful creation message conflicts with the unchanged results list, encouraging repeated creation attempts, manual refreshes, or selection of the wrong asset.

## Evidence

PDF pp. 1 and 6: “Asset Created. User needs to refresh the Dialog”; Select Asset flow. [Collab Manager.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Collab%20Manager.pdf)

## Recommendation

Source recommendation: Refresh the asset list automatically, select or highlight the newly created asset, and show confirmation such as Asset created and selected. If refreshing takes time, display progress and preserve the user’s search context.

## Key Gaps / Dependencies

Not provided
