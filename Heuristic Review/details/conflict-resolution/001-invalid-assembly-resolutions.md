# Invalid assembly resolutions

- **Severity:** 4 – Catastrophic
- **Heuristics violated:** Error prevention; Match between the system and the real world; User control and freedom
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691856714405)

## Description

Conflicts can be resolved as separate technical records even when the affected cable, spacer, connector, busbar, or linked attributes form one engineering unit. A junior designer may create a technically merged but physically or electrically incoherent model by combining incompatible values. This is difficult to detect and may propagate incorrect design data.

## Evidence

PDF pp. 5, 16–17, assembly and relationship-conflict analysis; recording discussion about relationship and assembly handling. [2026\_08\_Co…lution.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/2026_08_Conflict%20Resolution.pdf)

## Recommendation

Source recommendation: Group tightly coupled elements under their engineering object and enforce valid resolution combinations. Selecting a parent decision should preview and apply its dependent changes. Permit part-level resolution only for assembly types explicitly configured to support it.

## Key Gaps / Dependencies

Not provided
