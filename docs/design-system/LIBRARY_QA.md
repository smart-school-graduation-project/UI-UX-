# Gate 4 | Validation record

17 December 2026 · Local design round trip and upload receipts

The [.fig archive](EduSmart-Library.fig) passed its ZIP integrity check and was reopened from disk with OpenPencil 0.18.0. See the [file format reference](https://openpencil.dev/reference/file-format) and [compatibility notes](https://openpencil.dev/reference/figma-compatibility). These results describe the local reader. Figma import and publication have not been verified.

| Check | Result |
| --- | --- |
| Pages | 3 |
| Component sets | 46 |
| Auto Layout variants with corresponding property options | 235 of 235 |
| Instances resolving to their masters | 8 of 8 |
| Property definitions | 46 variant and 57 text |
| Text property references | 366 |
| Text nodes with valid local text styles | 798 of 798 |
| Variables | 101 colors and 39 numbers |
| Local styles | 32 bilingual text, 6 grid and 2 elevation |
| Unresolved variable references | 0 |
| Unbound visible layer fills, strokes or nonzero Auto Layout gaps in audit | 0 |
| Color values compared against Tokens.json | 101 exact matches |
| Grid samples | 360 and 390 at 4 columns, 768 at 8, 1280 through 1920 at 12 |
| Preview bounds and font advances | No clipped child bounds or overlong sample strings detected in the board layout |
| PDF rendering | Windows PDF opened and rendered all 15 vector pages and 16 indexed pages |
| Indexed navigation | 15 board links and 15 return links |

Geometry such as chart heights, specimen widths, grid offsets, fixed icon paths and effect opacity uses explicit values. Motion is specified in tokens. Calendar and chart values are examples. Text was measured against the local fonts during preview generation. Recheck metrics after importing the .fig.

## Figma review receipts

The uploaded SVG bytes matched the SHA-1 values returned by Figma. The Starter limit prevented a screenshot of the resulting nodes. Compare these against the indexed PDF when inspecting the remote file.

| Group | Root node | SHA-1 |
| --- | --- | --- |
| 01-Controls | 1:2 | 657fc64aef2dddeba850d1a8b6eca06af332777b |
| 02-Navigation-Data | 1:1290 | 2a8b2ca73b1b022a618d76445d75bf996a87f78e |
| 03-Feedback | 1:2440 | eeff7d6a44fe387cd35157e3ece05948687934d6 |

Local .fig SHA-256 is 9699bd2f14c2df7c3a27a1d17784938199f60b6dbf83d8c6843d76ec0b79ec35.


Upload hashes refer to the original batches. Local source boards and review PDFs are retained separately.
