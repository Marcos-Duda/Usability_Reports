# Shortcuts conflict with AccuDraw

- **Severity:** 3 Major
- **Heuristics violated:** Consistency and standards; Error prevention; Flexibility and efficiency of use
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691814058500)

## Description

Arrow-key shortcuts reportedly do not work reliably because input is intercepted by AccuDraw or the current selection context. This makes documented controls unpredictable and may trigger an unintended operation instead of modifying cable placement.

## Evidence

Shortcut discussion: “these shortcuts do not work,” “it conflicts with AccuDraw,” and “keyboard arrows, shortcuts do not work.” [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_152233-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Define command-specific input priority so cable-placement shortcuts work whenever the placement tool has focus. Detect conflicts with AccuDraw, avoid assigning the same keys to concurrent actions, display the active input mode, and add conflict cases to automated and manual keyboard testing.

## Key Gaps / Dependencies

Not provided
