# Replacement breaks geometry

- **Severity:** 3 Major
- **Heuristics violated:** Error prevention; Match between system and the real world
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691811734942)

## Description

Replacing a connector with one of a different size does not appear to adjust the connected bus automatically. Users must locate a separate stretch operation, increasing the risk of gaps, overlaps, or incorrect modeled dimensions.

## Evidence

19:10–20:05, changing connector size and then manually stretching the bus.

## Recommendation

Source recommendation: Recalculate the bus endpoint automatically when connector dimensions change. Preview the geometry change and warn the user before applying it if alignment or design constraints cannot be maintained. [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261127_135913-Meeting%20Recording.mp4)

## Key Gaps / Dependencies

Not provided
