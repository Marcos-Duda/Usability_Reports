# Placed rotation changes automatically

- **Severity:** 3 – Major
- **Heuristics violated:** Match Between the System and the Real World; User Control and Freedom
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859801826)

## Description

After a symbol is placed, its rotation can change automatically instead of retaining the orientation chosen during placement. This breaks the user's expectation that committing the preview preserves the state they just approved and may produce incorrectly oriented equipment. [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Evidence

Big UX Problem? Placement and rotation; “When a symbol is placed, it will rotate automatically. The symbol should have the placed rotation…” [Symbol Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Symbol%20Placement.pdf)

## Recommendation

Source recommendation: Preserve the previewed orientation when placement is committed. If an engineering rule requires automatic alignment, preview that alignment before commitment and explain what the symbol is snapping or aligning to.

## Key Gaps / Dependencies

Not provided
