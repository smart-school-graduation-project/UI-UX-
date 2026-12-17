# EduSmart Academy | Developer handoff

**Gate 7 approved · Design handoff · 17 December 2026**

[Start here](../../README.md) · [Screen designs](TRACEABILITY.md) · [Original image assets](../figma/homepage/assets/)

[Approved scope](READINESS.md) · [Architecture](FRONTEND_ARCHITECTURE.md) · [Route index](TRACEABILITY.md) · [Design findings](qa/ISSUE_REGISTER.md)

## Find the right reference

| Need | Start here |
| --- | --- |
| Find a destination by role or URL | [ROUTES.csv](ROUTES.csv) lists 88 destinations, their IDs, source boards, Figma groups and PDF pages. |
| Inspect a screen | [Desktop index](TRACEABILITY.md) links all 142 vector boards. Use the indexed PDFs for quick visual review. |
| Inspect layout, language or behavior | [Six bilingual prototypes](../figma/gate6/README.md) cover 55 states for 23 destinations. Use the guide to adapt the other 65. |
| Inspect components | [State matrix](../design-system/COMPONENT_LIBRARY.md) · [Editable library](../design-system/EduSmart-Library.fig) · [Token values](../design-system/Tokens.json) |
| Find production candidates | [Asset inventory](ASSET_MANIFEST.csv) lists six approved logo variants and five demo images with checksums and permitted use. |
| Check accessibility and exceptions | [QA index](qa/README.md) links measurements, the approved stroke correction and remaining runtime checks. |

## Which design takes precedence

- Use direction A and the [graduation cap](../branding/LOGO_GUIDELINES.md). The original desktop screens define content, fields, navigation depth and task states. Narrow examples illustrate selected steps.
- Use the component library for names and properties. Apply **Border/Control #827A96** where controls need a clear boundary. [Corrected SVG examples](qa/Control-proofs.zip) are listed in the [retest log](qa/CONTROL_RETEST.csv). Older PDFs preserve the initial artwork.
- Start with fictional records. The school must confirm policies, live permissions and integrations. Figma cloud groups are visual references. Native import and playback remain unverified.

## Task walkthroughs

| Task | Design reference | Narrow and Arabic example | Acceptance |
| --- | --- | --- | --- |
| Find the school and apply | [Public site](../figma/public/EduSmart-Review.pdf), pp. 2–27 | [390 px](../figma/gate6/EduSmart-390.pdf), pp. 1–18 and 56–73 | A transfer can correct a missing report, review, receive a reference and check status without a portal account. |
| Recover access | [Sign-in](../figma/public/12a-Sign-in.svg) and pp. 28–35 | pp. 19–26 and 74–81 | The identifier remains after error. A submitted password never reappears in a form after rejection. |
| Place a learner | [Admin](../figma/portals/EduSmart-Admin.pdf), A02–A07 and A28 | admin → compare → place → roster | Confirm identity, capacity and guardian before creating a student. Capture the placement outcome. |
| Teach and return work | [Teacher](../figma/portals/boards/T01.svg), T04–T12 | teacher → register → recorded and task → publish | Late and absent remain distinct. A draft is private. Publication and returning feedback are separate. |
| Submit an assignment | [Student](../figma/portals/boards/S01.svg), S07–S12 | learner → submit → offline → submitted | Recover the same attempt, display a receipt and display a returned grade only when available. |
| Check two children | [Family](../figma/portals/boards/P03.svg), P01–P09 and P21 | parentNav → parent or adam | The name and record ID scope alerts, invoices, receipts and actions. A pending payment cannot be submitted again. |
| Study a lesson | [Assistant](../figma/portals/boards/X02.svg), X01–X10 | chat → source → chat → quiz | Open the cited page, explain missing evidence, retry a practice answer and leave official grades unchanged. |

## Foundation and composition contract

- Use [Tokens.json](../design-system/Tokens.json) and [type roles](../branding/TYPOGRAPHY.md). The palette contains 101 color variables. Use semantic roles for main and muted content, inverse text, surfaces, control edges, action states, focus and disabled controls. Reserve orange, mint and yellow for accents with dark text.
- Use 8 px increments with 4 px detail alignment. Controls use an 8 px radius. Cards use 12 px, feature media 20 px and prominent public actions may use a pill. The target is at least 44 × 44 px. Dense table rows use 44 px, regular rows 64 px. Keep avatars and check marks within bigger action targets.
- [Width rules](../design-system/RESPONSIVE_GUIDELINES.md) set 12, 8 and 4 columns. At 1440 use 96 px public margins and 24 px gutters. The full desktop portal rail is 246 px in Gate 5. Gate 6 adapts this to 252 px with 36 px inner spacing. Use 252 px for the flexible portal shell and preserve room for long translated labels. At 768 and below move the rail to the menu.
- The [Arabic guide](../design-system/RTL_GUIDELINES.md) governs text, icon direction and reading order. Preserve inline codes, account references, school logo, images and mathematical expressions. The locale switch should preserve selection and error state.
- [Accessibility review](qa/ACCESSIBILITY_REVIEW.md) lists design and execution checks. Show selection and focus as different states. Announce progress, errors and outcomes. Restore focus after dismissal. Keep enough space for an Arabic hint wrapping onto two lines.

## Component usage

| Work area | Library families | Required handling |
| --- | --- | --- |
| Entry and forms | Button, Field, Choice, File, Menu | Persistent labels, disabled reasons, upload progress, per-file retry, validation and final review. Keep the public CTA separate from table actions. |
| Navigation | Navigation, Locale | Highlight the current item and group, preserve context on Back and restore focus after closing the compact menu. |
| Records | Data, Content, Calendar | Keep filters with pagination. Preserve IDs, text statuses and actions when moving to cards. Offer a text view of chart values. Reset stale selection on a scope change. |
| Recovery | Feedback, Overlay | Use inline errors for corrections, a dialog for irreversible actions and a drawer for filters. Cover empty, loading, error, success, validation, no results, permission denied, confirmation and network failure. |
| Study | Assistant, Feedback | Group prompts and answers by course. Separate student content from generated explanations and attach the document, page and jump action to an answer. |

## Admission fields

The [student step](../figma/public/10a-Student.svg) is the reference for names in both languages, date of birth, gender, nationality, city, year, stage and grade. A short prototype example omits several of these values. Preserve the full approved form in the build.

| Step | Inputs and decisions | Recovery |
| --- | --- | --- |
| 1 · Student | Two names, birth date, gender, nationality, city, academic year, stage and grade | Changing stage invalidates only incompatible grades. Show the invalid field and a correction. |
| 2 · Guardian | Name, relationship, email, primary phone, occupation and home address. Alternative phone and national ID are optional in the design. | Use fictitious values only. Keep a valid contact when another field fails. |
| 3 · Education | [First enrollment](../figma/public/10c-First-enrollment.svg) or [transfer](../figma/public/10c-Transfer.svg). For transfers include previous school, grade, year and optional results. | Never submit stale transfer fields after switching to first enrollment. |
| 4 · Files | [Document step](../figma/public/10d-Documents.svg) shows birth certificate, guardian ID and student photograph, plus previous school certificate for transfers. Other documents are optional. | Show the configured format and size before selection. Keep per-file status. Missing transfer certificate blocks review in the sample. |
| 5 · Review | [Complete review](../figma/public/10e-Review.svg) with edit access, confirmation and one submit action | Preserve the draft on error. Check the submission outcome before retry. Never use a sample reference as a real record. |

The document set is a design assumption subject to school confirmation. The compact two-file transfer is an interaction example. Track an application using reference and guardian email. Use neutral no-match copy. Separate the first confirmation from later school decisions.

## Assets and permissions

[ASSET_MANIFEST.csv](ASSET_MANIFEST.csv) records source paths, hashes, uses and release status for 11 assets. The six outlined cap variants come from the owner-supplied mark and project lettering. Use [Academy](../branding/graduation-cap/EduSmart-Academy.svg) on light backgrounds and [Inverse](../branding/graduation-cap/EduSmart-Inverse.svg) on dark ones. Use [Compact](../branding/graduation-cap/EduSmart-Compact.svg) when space is limited. Preserve the tassel on the right. Confirm brand rights before external publication.

The five [image assets](../figma/homepage/assets/) are synthetic design concepts. The eight embedded public placements matched their source PNGs byte for byte. School authorization for publication has not been established. Keep them labeled as demo material or replace them with authorized images. Never present them as actual students or campus evidence.

The local font metadata declares SIL OFL 1.1. Retain the matching license notices with any future distribution of font binaries. Check the source notices for [Plus Jakarta Sans](https://raw.githubusercontent.com/google/fonts/main/ofl/plusjakartasans/OFL.txt), [Fraunces](https://raw.githubusercontent.com/google/fonts/main/ofl/fraunces/OFL.txt) and [Alexandria](https://raw.githubusercontent.com/google/fonts/main/ofl/alexandria/OFL.txt). The review bundle contains rendered type and references. No binaries are installed into the application.

## Acceptance

Use the route ID, locale, viewport, role and state to identify each test. Compare the result to the full desktop reference and the matching compact example where available. For the 65 desktop-only destinations, verify English and Arabic at a narrow width. See [release checks](READINESS.md) before publishing.
