# Gate 6 | Prototype verification

17 December 2026 · Review evidence for the responsive, Arabic and interaction scope

The six screen sets contain 55 states per language. Each has two flow starts and 110 frames. They are representative journeys derived from the approved public site, portals and study assistant. The Gate 3 and 5 PDFs remain the full desktop inventory. This set prioritizes admission, authentication and daily tasks. Supporting home sections are condensed into linked cards. Some scenarios deliberately visit an error state before success. Buttons simulate transitions. Forms use fixed examples. No authenticating, file transfer, payment or live AI takes place.

## File and interaction checks

| Width | Frames | Click targets | Columns | Minimum target |
| --- | --- | --- | --- | --- |
| 360 | 110 | 676 | 4 | 44 × 44 px |
| 390 | 110 | 676 | 4 | 44 × 44 px |
| 768 | 110 | 676 | 8 | 44 × 44 px |
| 1280 | 110 | 1,078 | 12 | 44 × 44 px |
| 1440 | 110 | 1,078 | 12 | 44 × 44 px |
| 1920 | 110 | 1,078 | 12 | 44 × 44 px |

- Read the annotation rectangles and destination IDs directly from each PDF. All 5,262 match the interaction map. For every width, every screen can reach every other screen through the available actions, including the language switch. The selection areas passed bounds and overlap checks. No text bounds failures or same-baseline collisions were flagged by the local renderer.
- Windows PDF opened all 660 pages and rendered a sample of seven pages per file. Representative mobile, tablet and wide screens were inspected. PDF navigation depends on reader support for internal links. The PDF pages are rendered artwork, without editable fields or a tagged reading order.
- The six local .fig files were generated with the OpenPencil exporter and the embedded Kiwi schema. We decoded the saved files and matched all 5,262 ON_CLICK destinations against the same map, including the two starting points in each file. Each archive contains both student images. The frames use fixed breakpoint compositions, horizontal constraints, grid definitions and Auto Layout on navigation hit areas. Body layouts are explicitly composed per size. They are not continuously resizing components linked to the Gate 4 library.
- Figma MCP Starter limits blocked native editing and cloud screenshot inspection. Import and presentation playback in Figma remain unverified. The remote review groups are static SVG trees with outlined text. Check image fills, font baseline, link activation and layer positions after native import. Use the PDFs for the independently verified navigation structure.
- No live keyboard, screen reader, payment, authentication or device tests were run. Flow checks verify authored geometry and destinations.

## Figma vector receipts

| Group | Node | SHA-1 |
| --- | --- | --- |
| [390-Home](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-2) | 1:2 | c856d2548ced9a27470b6ed6344d142e225b48d9 |
| [390-AR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-181) | 1:181 | 086c6208e5c0571e98e20355bfe146bcefe005bf |
| [390-EN](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-2397) | 1:2397 | 07a9dc8cefd21827dc7cb8ee5ff1fcdf5ec86410 |
| [360-Home](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-4613) | 1:4613 | 1494b84319443c360eeae350b0f357b1ad467e7e |
| [360-AR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-4792) | 1:4792 | 34865639e6d1020474483254b1eb214dff668575 |
| [360-EN](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-7008) | 1:7008 | 3d2848c9b3602cba949bc85f7039147ccac9283c |
| [768-Home](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-9224) | 1:9224 | 4012250fdc6d66f29f31bb6e71f3d74e5eaf5a54 |
| [768-AR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-9403) | 1:9403 | 2a0278bea8cfc8334c418a223f25ba48680e0bc0 |
| [768-EN](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-11667) | 1:11667 | 2cb5231d671902b38dfefb5ca219c8b409bae410 |
| [1440-Home](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-13931) | 1:13931 | 7642c47aad9105dc46df86b7c5a0ea297ac44f22 |
| [1440-AR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-14126) | 1:14126 | 98c4e0f651202328f530e2c0163f565b83622277 |
| [1440-EN](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-17088) | 1:17088 | 51bb85aec995d108b79436f6e96d3d6c26f0b9b0 |
| [1280-Home](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-20050) | 1:20050 | 02060ceaa016d1fae923c225b51ef3f2b5db9519 |
| [1280-AR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-20245) | 1:20245 | a1e5c872085613871ab68b756021af8578730eda |
| [1280-EN](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-23207) | 1:23207 | 2ee88842c33327e7c21bf03c3798acdc642ff1b7 |
| [1920-Home](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-26169) | 1:26169 | 69294f9965a10325ecefb839e32af504d8770025 |
| [1920-AR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-26364) | 1:26364 | 6641b5278dd2c1608df1bd602045e6112ffc567f |
| [1920-EN](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-29326) | 1:29326 | f3ddccd0f4f5350a00ba2231efa99c67e455f6e5 |


Upload hashes refer to the original batches. Local source boards and review PDFs are retained separately.
