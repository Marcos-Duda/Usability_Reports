# Auto-hiding left panel

- **Severity:** 3 Major
- **Heuristics violated:** User Control and Freedom; Visibility of System Status; Consistency and Standards
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691859509254)

## Description

The left panel hides automatically and can also open when the pointer merely passes over its activation area. Junior designers may lose access to the Catalog Browser, Parts Tree, or Equipment Browser without understanding what changed or how to restore the panel, while accidental opening can obscure the model and interrupt placement work.

## Evidence

Assessment board: Panels and widgets - Structure, “It hides” annotation; the same behavior is repeated in the right-side annotation. [2026\_01\_UX…gn App.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_01_UX%20Assessment%20-%20S+%20Design%20App.pdf)

## Recommendation

Source recommendation: Keep the panel visible by default for new users. Provide an explicit collapse/expand control with a persistent icon, tooltip, and clear selected state. If auto-hide remains available, make it an opt-in setting and add a short hover delay to prevent accidental activation.

## Key Gaps / Dependencies

Not provided
