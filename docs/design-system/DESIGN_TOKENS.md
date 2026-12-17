# Foundation inventory

EduSmart • Foundations in the local Gate 4 candidate contains 101 colors and 39 numbers, including 13 spacing values. Primitive ramps and semantic roles are in [the palette](../branding/COLOR_PALETTE.md). Reuse the 32 [text styles](../branding/TYPOGRAPHY.md). Verify variable bindings before library publication.

- Space in px — 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 120. Prefer multiples of 8. Use 4 for fine alignment.
- Layout samples — 12 columns at 1280, 1440 and 1920. Start 1440 at 96 px margins and 24 px gutters. Use 8 columns at 768 and 4 at 390 and 360. Verify during approved responsive design.
- Radius — 8 controls, 12 content, 20 feature media. Use full circles for portraits and occasional actions. Border 1 px, strong selection 2 px.
- Elevation — flat default, menus 0/4/16 at 10% ink, dialogs 0/12/36 at 16%. Use an outline when elevation is insufficient.
- Icons — 16 compact, 20 controls, 24 navigation, 32 emphasis. Motion — 120 ms feedback and 200 ms panel changes. Provide reduced-motion alternatives.

[Gate 4 values](Tokens.json) include the six viewport samples, controls at 44, 48 and 56 px, a 4 px detail radius and full circles represented by a radius of 999. Grid counts, motion durations and breakpoints are reference values. The earlier cloud collection includes colors and spacing. The full set is in the local .fig candidate. See the [audit](LIBRARY_QA.md) before publication.
