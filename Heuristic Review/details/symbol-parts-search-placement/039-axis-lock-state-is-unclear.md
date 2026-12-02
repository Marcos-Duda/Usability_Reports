# Axis lock state is unclear

- **Severity:** 4 – Catastrophic
- **Heuristics violated:** Visibility of System Status; Error Prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859801826)

## Description

AccuDraw's X/Y/Z locking does not provide a sufficiently clear indication that a dimension has been locked. A novice can therefore continue manipulating an element without realizing that movement is constrained, increasing the likelihood of incorrect placement or confusing results. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Evidence

AccuDraw; note states that locking X, Y, or Z provides an unclear indication that the dimension is locked. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Recommendation

Source recommendation: Make locked axes unmistakable through a persistent locked visual state, such as a lock icon plus highlighted axis/dimension. The state should remain visible until unlocked and be reinforced in the active placement prompt.

## Key Gaps / Dependencies

Not provided
