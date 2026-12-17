# Design QA evidence

[Developer handoff](../DEVELOPER_HANDOFF.md) · [Issue register](ISSUE_REGISTER.md) · [Accessibility review](ACCESSIBILITY_REVIEW.md)

| File | Records | How to use it |
| --- | --- | --- |
| [Contrast pairs](CONTRAST.csv) | 56 | Review the lowest ratios first. Counts refer to portal and bilingual text runs. |
| [Public color samples](PUBLIC_COLOR_SAMPLES.csv) | 1,383 | Use board and outline ID to locate a text sample. Rows are ordered by estimated contrast. Backdrop share is the fraction of neighboring samples matching the dominant color. |
| [Control retest](CONTROL_RETEST.csv) | 816 | Match set, board and rectangle to the [corrected vector copies](Control-proofs.zip). The approved border is #827A96 on white. |
| [Screen checks](SCREEN_CHECKS.csv) | 660 | Filter by width, state and language. Each Source member is a path inside [Screen-sources.zip](../../figma/gate6/Screen-sources.zip). Checksums identify exact SVG bytes. |
| [Interaction map](../../figma/gate6/Interaction-map.csv) | 5,262 | Join on Width and Frame. Use Page and Target page for the matching PDF. |

The PDF review copies contain the visual previews. The SVG source and audit data remain available independently. Static checks cannot establish keyboard, browser or assistive technology behavior.
