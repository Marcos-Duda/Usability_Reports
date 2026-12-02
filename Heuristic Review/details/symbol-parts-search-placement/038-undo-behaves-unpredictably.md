# Undo behaves unpredictably

- **Severity:** 4 – Catastrophic
- **Heuristics violated:** User Control and Freedom; Consistency and Standards
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859801826)

## Description

Undo does not consistently correspond to the user's perceived action. A symbol placement may require CTRL+Z twice, entering an incorrect AccuDraw measurement can also be affected by undo, and a multi-item copy requires a separate undo for every copied item. This makes recovery unpredictable and increases the chance of undoing more or less work than intended. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Evidence

Placement → Keystrokes (CTRL+Z, ESC) and Copy process; notes mention needing CTRL+Z twice after placement, AccuDraw interactions, and individual undo operations for copied items. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Recommendation

Source recommendation: Define undo around complete user transactions. One placement or one multi-object copy should equal one undo step. Review the AccuDraw/placement command stack so CTRL+Z reverses the most recent committed user action exactly once.

## Key Gaps / Dependencies

Not provided
