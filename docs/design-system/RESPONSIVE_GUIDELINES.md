# Responsive behaviour

[Gate 6 review paths](../figma/gate6/README.md) · [Checks](../figma/gate6/QA.md)

| Width | Columns | Outer margin | Gutter | Navigation |
| --- | --- | --- | --- | --- |
| 360 and 390 | 4 | 20 | 16 | Compact menu |
| 768 | 8 | 32 | 16 | Compact menu |
| 1280 | 12 | 64 | 24 | Full navigation |
| 1440 | 12 | 96 | 24 | Full navigation |
| 1920 | 12 | 180 | 24 | Centered content |

All values are in pixels. These are public content guides. The wide prototype at 1920 uses a 180 px margin to cap the hero at 1560 px. Portal content uses a 252 px desktop sidebar and 36 px inner margins. Compact views replace the rail with a labeled menu destination and retain role and language context.

Use a single form column on phones. For four or more fields, use two columns at tablet and desktop sizes. Put the next action below all fields and correction text. Record cards preserve the name, identifier, status and action. Give every chart column a readable numerical label. Keep touch areas at least 44 × 44 px. Preserve source and draft context when returning from the assistant or a failed transfer.

## Interaction handoff

Use the visual reading order for focus. Tab moves through controls and Shift+Tab reverses it. Enter activates a link. Enter or Space activates a button. Escape closes the menu and restores the trigger. On state changes move focus to the new heading or the first invalid field. Announce the error and retain safe values. The focus treatment is a 2 px high-contrast outline separated by 2 px. Avoid scrolling an action under a sticky element.

The review uses instant transitions, including language and error changes. During later implementation, allow 120 ms for feedback and 200 ms for opening panels, with zero duration for reduced motion. Keyboard behaviour is a design requirement and has not been verified in a running application.
