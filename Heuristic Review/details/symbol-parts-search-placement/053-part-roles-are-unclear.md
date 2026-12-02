# Part roles are unclear

- **Severity:** 3 - Major
- **Heuristics violated:** Match between the system and the real world; Help and documentation; Error prevention
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691860164006)

## Description

The interface uses Primary, Additional, and Compatible part concepts without explaining their relationship or the effect of each choice. It is also unclear whether these parts must be connected to a symbol. Junior designers may make incorrect assignments because the terminology and underlying data rules are not exposed at the point of use.

## Evidence

Placement and Parts Dialog sections; annotations: “Need help understanding the selection of Primary and Additional here,” “Aren’t these supposed to be connected to a symbol?” and “Part Type is what users need to choose here in order to proceed.” [Parts Placement.pdf | PDF](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Microsoft%20Copilot%20Chat%20Files/Parts%20Placement.pdf)

## Recommendation

Source recommendation: Add concise definitions beside the controls, for example: Primary part: the main catalog item represented by this symbol and Additional part: associated hardware included with the item. Show valid combinations, explain whether a symbol is required, and prevent incompatible role assignments.

## Key Gaps / Dependencies

Not provided
