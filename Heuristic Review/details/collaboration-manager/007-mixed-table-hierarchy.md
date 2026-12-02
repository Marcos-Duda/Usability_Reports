# Mixed table hierarchy

- **Severity:** 2 – Minor
- **Heuristics violated:** Recognition rather than recall; Aesthetic and minimalist design; Consistency and standards
- **ADO:** Not provided
- **Source:** [Miro item](https://miro.com/app/board/uXjVEVGGCiw=/?moveToWidget=3458764691853004196)

## Description

The “Number” column combines the work-order number, asset name, and work-order branch in one location. This weakens the table’s information hierarchy and makes scanning, comparing, sorting, and understanding the relationship between values difficult for users unfamiliar with Bentley terminology.

## Evidence

Collaboration Manager table review: “You do have the work order number, but you also have the asset name and you also have your work order branch all in the same column.” [Meeting wi…Recording | Video](https://bentley-my.sharepoint.com/personal/marcos_duda_bentley_com/Documents/Recordings/Meeting%20with%20Marcos%20Duda-20261128_090538-Meeting%20Recording.mp4)

## Recommendation

Source recommendation: Separate Work order number, Work order name, Asset, Branch, State, and Owner into clearly labeled columns. Permit sorting and filtering, and allow users to hide lower-priority columns. Add concise tooltips for domain-specific terms such as branch.

## Key Gaps / Dependencies

Not provided
