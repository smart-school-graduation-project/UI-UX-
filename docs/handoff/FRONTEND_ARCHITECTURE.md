# Frontend architecture

Phase 22 · Approved at Gate 7 · Frontend team handoff

## Graduation build

Use React with TypeScript, Vite and a client router. It favors one fixture-driven project for public pages and school workspaces. It assumes a demo host that supports deep-link fallback. Reassess a pre-rendered public entry if discoverability or hosting requirements change. Specific dependency versions and hosting remain open.

The project has no frontend source at this point. Keep the first build local and use fictional data. Reuse approved design assets and scoped styles. Avoid introducing another component theme. Confirm dependency versions and current tooling at implementation time.

## Routing and modules

[ROUTES.csv](ROUTES.csv) is the route map. Use one locale prefix, en or ar. The path after it selects the public shell, auth view or one of four workspaces. Examples include /ar/admissions/apply, /en/admin/admissions, /ar/teacher/attendance, /en/student/assistant and /ar/parent/fees. The route map names destination templates. List children, detail drawers, form steps and recovery states are local states within those templates unless a bookmarkable task requires a separate route.

| Boundary | Owns | Shared contract |
| --- | --- | --- |
| Application shell | Locale, session, route selection, unavailable and denied views | Restore the intended allowed route after sign-in. Sign-out clears role and child context. |
| Public site | School pages, stages, features, events, contact and policies | Reuse public navigation and the approved language switch. Preserve event list filters on Back. |
| Admissions | Wizard, attachments, review, receipt and tracking | Keep step validation separate from application status. Keep contact data out of URLs. |
| Admin | People, academics, learning, fees, announcements, reports, system | Carry year and class context, mark scope changes, keep one permission editor and show activity receipts. |
| Teacher | Classes, attendance, assignments, assessment, meetings | Keep class and date with edits. Distinguish draft, published, returned and released results. |
| Student | Courses, deadlines, submissions, results and help | Keep current course and attempt receipt. Separate practice work from official assessment. |
| Family | Child switch, monitoring, ledger, receipts and notices | Clear incompatible selection before rendering the next child. Restore a known safe summary when a linked record cannot be opened. |
| Study assistant | Course, source reader, questions, feedback and practice | A cited answer links to the source page. Missing evidence, source failure and optional retry have distinct states. |
| Shared UI | Tokens, controls, focus, navigation, state views, localization | Order components by reading direction. Use accessible names, visible labels and text alternatives to graphics. |

## Data model and service boundary

Maintain three types of state. Put shareable non-sensitive filters such as the selected term, sorting and page in route state. Keep pending inputs, selected records and scope-sensitive drafts in the current session. Fetch lists and records through domain-specific adapters with a common loading, response and error shape. Avoid adding a second global store until there is a demonstrated shared state problem.

Start with deterministic fixtures for success, slow response, missing records, forbidden access, validation and unknown submission outcome. Use neutral fictional records. Do not accept real IDs, uploads or payments in the graduation demo. Production endpoints and credentials remain outside Phase 23.

| Domain | Inputs to confirm in Phase 24 | Outcomes required by the design |
| --- | --- | --- |
| Session | Identifier, role intent, recovery request and destination | Authorized role and capabilities, mismatch, timeout, invalid or expired reset and sign-out |
| Admissions | Year, stage, route, application revision, document category and submission reference | Validation by field, missing certificate, duplicate learner, capacity, completed enrollment and traceable receipt |
| Roster and attendance | Year, class, period, teacher, student, date and revision | Present, late, absent, excused, save conflict, confirmation and corrected count |
| Learning and results | Course, audience, deadline, attempt, submission file and mark visibility | Draft or published, successful receipt, retry without duplication, grade released or withheld |
| Family finance | Linked child, invoice, amount, currency, transaction reference | Pending, declined, settled, overdue and a receipt scoped to the original invoice |
| Assistant | Course, authorized file, source version, page and question | Cited answer, unsupported question, disconnected reader, retry, feedback and practice summary |
| Shared lists and support | Role, scope, filter, sort order, page and ticket state | Empty list, no matches, invalid filter, unread or read, named owner and next action |

Permissions in the UI determine what controls to show. Before real integration, the service must independently enforce access to every learner, child, record and file. In the demo, decline mismatched fixture requests. A selected role is a navigation preference. Treat previously requested data as obsolete on account, year, child or course changes. Key results by that context. Discard stale responses so another child's balance or another teacher's grades cannot replace the current view.

On an ambiguous submission result, reconcile the previous attempt before trying again. Payment UI stops at review, cancellation or fixture outcome. Never collect card data in the project. Future service details require a separate contract review.

## Localization and accessibility

Group translated content by domain. Set language and writing direction at the document boundary, use logical layout alignment and isolate Latin identifiers. Format dates and currency for the chosen language. Preserve the selected child and task on a language change. Preserve the approved illustration orientation. Keep Arabic type metrics separate from Latin.

Use native semantics for controls, navigation, landmarks, dialogs and tables. Manage route-change focus, move to validation feedback after an invalid submission and restore the initiating control when an overlay closes. Provide an accessible chart summary and tabular data alternative. Follow [the QA matrix](qa/ACCESSIBILITY_REVIEW.md) for testing and [the width guide](../design-system/RESPONSIVE_GUIDELINES.md) for layouts.

## Delivery order

1. **23.1 foundation and public.** Establish the local project, tokens, fonts, locale switch and route dispatch. Validate the 1440 homepage and the 360 Arabic layout first. Continue through all public targets, admissions, tracking, sign-in and recovery.
2. **23.2 workspaces.** Build shared lists and state views. Demonstrate enrollment into a roster, class attendance, assignment publication, submission recovery, guardian switching and assistant evidence. Extend to remaining role destinations using the route inventory.
3. **24 contracts and integration.** Confirm service capabilities and response semantics before replacing each fixture adapter. Keep real writes and credentials out of demo verification.
4. **25 testing and delivery.** Record pass or failure by route, locale, width, data state and role. Include browser navigation, reload, long names, keyboard-only paths, scaling and screen-reader checks. Report unresolved release dependencies.

Test fixtures must include two children, a teacher with multiple classes, a transfer applicant with missing documentation, a failed upload with an eventual receipt, pending and failed payments, and a question outside the selected source. Pair automated route and state checks with manual keyboard, RTL and visual checks. Record a result for each desktop-only adaptation before calling coverage complete.
