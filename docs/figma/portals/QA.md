# Gate 5 | Design checks

## What was verified

- Reopened the local .fig with OpenPencil 0.18.0. Three pages contain 102 unique frames, 6,111 editable text layers with local style references, 30 local type styles and 101 color variables. All variable references resolved. The cap and wordmark remain outlined as approved. See the [OpenPencil format reference](https://openpencil.dev/reference/file-format).
- The admin and teacher workspaces have separate pages. Student, family and assistant groups share the third page. Match frames to review IDs by name. The local conversion uses fixed layouts and named layers. It does not instantiate or publish the Gate 4 masters. There are no prototype connections.
- Screen proofs use the approved local fonts. At generation time, the bounds check found no text extending beyond the 1440 × 1024 boards and no intersecting text runs on a shared baseline. Representative dashboards, records, forms, access controls and assistant states were visually sampled. These are static checks, without participant testing.
- The 103-page combined and 31-page admin review PDFs opened in Windows PDF. Index destinations and return destinations were checked programmatically for all 264 links.
- Each SVG group was placed by Figma MCP. Its response hash matched the local source bytes. Direct native component work and cloud screenshot checks are limited by the Starter MCP quota. Figma import, font rendering, layer positions and component linkage require a separate in-editor check. Use the approved library and SVG proofs as references.

## Upload receipts

| SVG | Node ID | SHA-1 |
| --- | --- | --- |
| 01-Operations | 1:2 | eae356401653a096196af25d914a198389726bc0 |
| 02-Academics | 1:1756 | 83f91fa9dca79f08543fac7b78fcd35b0488faa7 |
| 03-Governance | 1:3472 | a779d31235a5b8cb8161b0b3a9ca966d9835aa41 |
| 04-Teaching | 2:2 | ac6e2b2702c38185f9a62f3138c0f9c44fcefd5d |
| 05-Teacher-Updates | 2:1941 | 8c85d38481c34070bb8542aa5581b38bcd3160d6 |
| 06-Student-Day | 3:2 | dafafc874882d53ae37738d77ffa02fbb544d971 |
| 07-Results | 3:1545 | 2f1cbcf2b9dffc48a2790d4a03076f819c424871 |
| 08-Family-Fees | 4:2 | 30cadbdc73b410f8d56b8aabc1bf5dc409e9c669 |
| 09-Family-School | 4:1290 | e54e4f3370472756ba7185b5a692b23113d960b3 |
| 10-Study-Assistant | 5:2 | 2d986f04c19798590e9308f39d72dbbe0fa08eea |


Upload hashes refer to the original batches. Local source boards and review PDFs are retained separately.
