# EduSmart Academy | Component library

17 December 2026 · Gate 4 approved

[Indexed PDF](EduSmart-Library-Review.pdf) · [Vector PDF](EduSmart-Gate-4.pdf) · [Local .fig candidate](EduSmart-Library.fig) · [Token inventory](Tokens.json) · [Validation](LIBRARY_QA.md)

## Review in Figma

[Controls](https://www.figma.com/design/HNLkx5rpn3Xk5t0MwTW7AA?node-id=1-2) · [Navigation and data](https://www.figma.com/design/HNLkx5rpn3Xk5t0MwTW7AA?node-id=1-1290) · [Feedback and AI](https://www.figma.com/design/HNLkx5rpn3Xk5t0MwTW7AA?node-id=1-2440)

These links open three groups of five vector boards. Typography is outlined in this review file. The local .fig contains the component definitions, editable text, styles and instances. It was generated and re-opened with OpenPencil. Native Figma import, font substitution, interactive property changes and publication remain unverified. The Starter MCP limit blocked direct component creation and remote inspection. Keep this file separate from the approved public boards.

## Inspect the library

1. Open the local .fig in a separate draft. Use Plus Jakarta Sans, Fraunces and Alexandria. Check the cap and Arabic action against the first review board.
2. Open 08 · Foundations. The eight example instances include a long-name record, a success alert and an Arabic action. Change the primary button from Default to Loading and edit its Label. Confirm that other instances keep their own values.
3. In 09 · Controls & navigation, inspect Field/Input in Error. Preserve the visible label, value and correction hint. Keyboard focus needs a distinct outline. Prevent duplicate submissions while loading.
4. In 09 · Data & feedback, compare Data/Row at 64 and 44 px. Preserve column alignment. Use the long-name specimen to test the name column. If a name exceeds the column, allow expansion or access to the complete record.
5. Test the nine Feedback/State options. Use a dialog with an explicit Cancel choice before destructive changes. Restore focus to the trigger after dismissal. Keep a retry path on connection failure.

The current masters use fixed specimen widths and Auto Layout. Standalone controls expose text properties where listed below. Larger compositions such as tables contain sample layers. Their internal rows are not linked back to the individual row master. The English and Arabic action pair illustrates directionality. Full responsive and RTL screen validation belongs to later phases. These are design states with illustrative data, without live actions or AI services.

## Board index

Board numbers correspond to the vector PDF. The indexed PDF adds a contents page.

| Board | Review area | Vectors |
| --- | --- | --- |
| 01 | Foundations | [SVG](boards/Kit-01.svg) |
| 02 | Actions | [SVG](boards/Kit-02.svg) |
| 03 | Writing & validation | [SVG](boards/Kit-03.svg) |
| 04 | Choosing & finding | [SVG](boards/Kit-04.svg) |
| 05 | Selection & uploads | [SVG](boards/Kit-05.svg) |
| 06 | Menus & tabs | [SVG](boards/Kit-06.svg) |
| 07 | Navigation | [SVG](boards/Kit-07.svg) |
| 08 | Record details | [SVG](boards/Kit-08.svg) |
| 09 | Data tables | [SVG](boards/Kit-09.svg) |
| 10 | Metrics & trends | [SVG](boards/Kit-10.svg) |
| 11 | Events & dates | [SVG](boards/Kit-11.svg) |
| 12 | Notices | [SVG](boards/Kit-12.svg) |
| 13 | Waiting & recovery | [SVG](boards/Kit-13.svg) |
| 14 | Overlays | [SVG](boards/Kit-14.svg) |
| 15 | Study assistant & RTL | [SVG](boards/Kit-15.svg) |

## State matrix

A single choice property distinguishes variants in each family. The final column lists the exposed text properties. A dash indicates that the sample content is defined in the master.

| Component set | Choice | Options | Text properties |
| --- | --- | --- | --- |
| Button/Primary | State | Default, Hover, Pressed, Focus, Disabled, Loading, Error, Success, Selected | Label |
| Button/Secondary | State | Default, Hover, Pressed, Focus, Disabled | Label |
| Button/Danger | State | Default, Hover, Pressed, Focus, Disabled | Label |
| Button/Icon | State | Default, Hover, Pressed, Focus, Disabled, Selected, Loading | — |
| Button/Public | State | Default, Hover, Pressed, Focus, Disabled | Label |
| Field/Input | State | Default, Hover, Pressed, Focus, Disabled, Loading, Error, Success, Selected | Label, Value, Hint |
| Field/Textarea | State | Default, Hover, Pressed, Focus, Disabled, Loading, Error, Success, Selected | Label, Value, Hint |
| Field/Select | State | Default, Hover, Pressed, Focus, Disabled, Loading, Error, Success, Selected | Label, Value, Hint |
| Field/Date | State | Default, Hover, Pressed, Focus, Disabled, Loading, Error, Success, Selected | Label, Value, Hint |
| Field/Search | State | Default, Hover, Pressed, Focus, Disabled, Loading, Error, Success, Selected | Label, Value, Hint |
| Field/Message | State | Help, Validation, Success | Message |
| Choice/Checkbox | State | Default, Hover, Pressed, Focus, Disabled, Selected, Mixed, Error | Label |
| Choice/Radio | State | Default, Hover, Pressed, Focus, Disabled, Selected, Error | Label |
| Choice/Switch | State | Default, Hover, Pressed, Focus, Disabled, Selected, Error | Label |
| File/Upload | State | Default, Hover, Pressed, Focus, Disabled, Loading, Error, Success, Selected | Title |
| Menu/Option | State | Default, Hover, Pressed, Focus, Disabled, Selected | Label |
| Menu/Dropdown | State | Open, Selected, Loading, Empty | — |
| Navigation/Item | State | Default, Hover, Pressed, Focus, Disabled, Selected | Label |
| Navigation/Bar | State | Default, Active, Compact | — |
| Navigation/Sidebar | State | Expanded, Collapsed | — |
| Navigation/Tab | State | Default, Hover, Pressed, Focus, Disabled, Selected | Label |
| Navigation/Breadcrumbs | State | Default, Truncated | Current page |
| Navigation/Pagination | State | First, Middle, Last | — |
| Data/Badge | Tone | Neutral, Success, Warning, Error, Info | Status |
| Data/Avatar | Type | Initials, Fallback, Group, Small | Initials |
| Data/Row | State | Default, Hover, Pressed, Focus, Disabled, Selected, Dense, Long name | Initials, Name, ID, Class, Date, Status |
| Data/Header | State | Default, Ascending, Descending | — |
| Data/Table | State | Default, Dense, Loading, Empty | — |
| Data/Metric | State | Default, Positive, Attention, Loading | Title, Value |
| Data/Chart | State | Default, Selected, Empty, Loading | Title |
| Content/Card | State | Default, Hover, Pressed, Focus, Disabled, Selected | Title, Detail |
| Calendar/Day | State | Default, Hover, Pressed, Focus, Disabled, Selected, Today | — |
| Calendar/Month | State | Default, Selected | Month |
| Feedback/Alert | State | Information, Success, Warning, Error | Title, Message |
| Feedback/Notification | State | Unread, Read | Title, Detail |
| Feedback/Toast | State | Information, Success, Warning, Error | Message |
| Feedback/Tooltip | State | Light, Dark | Label |
| Feedback/Loader | State | Inline, Panel | — |
| Feedback/Skeleton | State | Card, Row | — |
| Feedback/State | State | Empty, Loading, Error, Success, Validation, No search results, Permission denied, Confirmation, Network failure | Title, Message |
| Overlay/Dialog | State | Confirm, Discard | Title, Message |
| Overlay/Modal | State | Details, Success | Title, Message |
| Overlay/Drawer | State | Filters, Details | Title |
| Assistant/Message | State | Student, Assistant, Thinking, Error | Message |
| Assistant/Composer | State | Default, Hover, Pressed, Focus, Disabled, Loading, Error, Success, Selected | Prompt |
| Locale/Action | Language | English, Arabic | — |

## Behaviour and scope

- Use one clear primary action per task. Reserve the pill with an arrow for public calls to action. Maintain a 44 px minimum interaction area around small glyphs and compact selection marks.
- Use the 8 px base rhythm with 4 px for fine adjustments. Feedback takes 120 ms, panels take 200 ms and reduced motion uses 0 ms. Transition tokens describe intended behaviour. Prototype wiring requires a later phase.
- Distinguish selection from focus. Preserve input on failure and explain corrections in text. Use notifications for records, short toasts for transient results and inline alerts when an action is needed.
- Sunday starts the sample week. It is a design assumption pending school confirmation. The date picker combines Field/Date and Calendar/Month. A solid date is selected and an outlined date is today.
- For Arabic, mirror directional controls and text alignment. Preserve the cap orientation, numbers, email addresses and identification codes.
- Use synthetic sample records only. The 5 MB file limit, accepted types, dates and retention text are examples pending operational confirmation.
