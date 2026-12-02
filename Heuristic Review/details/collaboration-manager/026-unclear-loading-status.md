# Unclear loading status

- **Severity:** 2
- **Heuristics violated:** Visibility of system status; Help users recognize, diagnose, and recover from errors
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860505781)

## Description

Users are uncertain whether the model is loading, downloading, locked, or stalled. Because opening a design may include a wait period, insufficient feedback can lead to repeated clicks, interruption, or the assumption that the Work Order is broken.

## Evidence

PDF pp. 1 and 5: research note about uncertainty over model-loading status; proposed flow mentions downloading with a progress bar. [Collab Manager.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Collab%20Manager.pdf)

## Recommendation

Source recommendation: Show named stages such as Downloading design, Preparing workspace, and Opening design, with progress or elapsed time. Disable duplicate launch actions and provide retry guidance when loading fails.

## Key Gaps / Dependencies

Not provided
