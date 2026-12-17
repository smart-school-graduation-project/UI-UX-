# Gate 7 | Build decision

17 December 2026 · Approved by the owner · Implementation paused

[Original decision brief](EduSmart-Gate-7.pdf) · [Developer handoff](DEVELOPER_HANDOFF.md) · [Route map](TRACEABILITY.md) · [Architecture](FRONTEND_ARCHITECTURE.md) · [Accessibility findings](qa/ACCESSIBILITY_REVIEW.md)

## What the decision covers

The owner authorized Phase 23 frontend work using React, TypeScript and Vite, including project setup and dependencies. The [frontend handoff](../../README.md) links the approved design files, images and implementation references. No application build is included. Use the approved higher-contrast control stroke in [D01](qa/ISSUE_REGISTER.md). Build the bilingual site and four role workspaces with fictional fixtures. Start with the approved homepage, admissions and authentication. Continue with linked school workflows and a simulated study assistant.

The proposal assumes a local graduation demo. It does not authorize collecting real personal information, connecting production accounts, charging families, publishing the school site or sending external messages. The policy text and service contracts remain illustrative.

## Approval history

All seven owner approvals were recorded on 17 December 2026. See [decision log](../DESIGN_DECISIONS.md) and [review evidence](../figma/DESIGN_REVIEWS.md).

| Gate | Approved scope | Evidence |
| --- | --- | --- |
| 1 | Supplied graduation cap, identity, palette and type | [Identity review](../figma/EduSmart-Gate-1.pdf) |
| 2 | Direction A, Playful Editorial | [Comparison](../figma/homepage/EduSmart-Gate-2.pdf) |
| 3 | Public and authentication desktop | [40 boards](../figma/public/EduSmart-Review.pdf) |
| 4 | Design foundations and reusable components | [46 sets](../design-system/COMPONENT_LIBRARY.md) |
| 5 | Four role workspaces and study assistant | [102 boards](../figma/portals/EduSmart-Gate-5.pdf) |
| 6 | Responsive examples, Arabic RTL and linked prototype | [Six widths and two languages](../figma/gate6/README.md) |
| 7 | Approved, ready for frontend handoff | [Delivery order](FRONTEND_ARCHITECTURE.md) |

## Evidence and outstanding decisions

- **Coverage.** All 88 destinations have desktop references. The 55 prototype states cover examples in 23 destinations. The other 65 require adaptation using the approved grid, Arabic and component guidance. Check both languages and at least one narrow viewport at acceptance. The route map records exactly which examples exist.
- **Design correction.** A separate proof set applies #827A96 to necessary control edges. The team can compare this against the approved originals on page 3 of the review. It uses an existing token. The owner approved this adjustment at Gate 7.
- **Design access.** Figma Starter limits prevented fresh remote inspection. Use the local proofs and linked PDFs now. Inspect native typography, image fills and prototype behavior when native access permits. The handoff cannot certify the imported files in Figma.
- **Implementation checks.** Keyboard, screen reader, zoom, reflow, text spacing and runtime state checks are open. No WCAG conformance claim. Record evidence before release.
- **School confirmation.** Confirm contact details, stage eligibility including Kindergarten, term calendar, fees, document policy, guardian identity handling, privacy and terms, image authorization, service permissions, meeting behavior and AI source access before use with real people.
- **Integration.** Phase 24 will require agreed API and error contracts. The first build uses a fictional applicant, teacher, learner and two-child family. All records remain illustrative.

No frontend project, dependencies, backend changes or external deployment were added during this handoff.
