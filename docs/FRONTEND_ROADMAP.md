# EduSmart Academy | Web frontend roadmap

**First deliverable · `PUB-01`.** The first pull request should let users open the home page at `/en` and `/ar`, switch languages, and open and close the mobile menu. Build the linked pages in the next milestone.

[1440 px home page](figma/public/01-Home.svg) · [360 px mobile layout](figma/gate6/EduSmart-360.pdf) · [Screen index](handoff/TRACEABILITY.md) · [Routes](handoff/ROUTES.csv) · [Web architecture](handoff/FRONTEND_ARCHITECTURE.md) · [Flutter roadmap](FLUTTER_ROADMAP.md)

## Current checkpoint

| Field | Web status |
| --- | --- |
| Updated | 2026-12-17 · Design handoff |
| Completed | Gates 1–7. Design references cover 88 destinations and 142 desktop boards. No web implementation tasks have passed yet. |
| In progress | None. Phase 23.1 is ready to start. |
| Next action | **W0.1** — Check for `web/package.json`, inspect the home designs below and set up the React project if absent. |
| Evidence | The handoff checkout contains designs and documentation. No `web/` directory, app lockfile or runtime test results were present. |
| Blockers | None recorded for setup. Verify Node.js and npm locally. API contracts and hosting are later decisions. |

## Execution order

Read [AGENTS.md](../AGENTS.md) and check the files and recent changes before resuming. Start with the first unfinished task whose prerequisites are met. Follow task numbers within each stage. For a partial task, finish the remaining work and repeat its checks before advancing.

| Order | Prerequisite | Ready to advance when |
| --- | --- | --- |
| W0 · Setup | Web implementation assignment | The app starts locally, shared styles load and locale routes resolve. |
| W1 · Home | W0 | Both home routes, menu and language switch pass W1.3. This completes the first deliverable. |
| W2 · Public site | W1 | All 19 public destinations work and W2.8 passes. This completes Phase 23.1. |
| W3 · Shared portal layout | W2 | Role navigation, access boundaries and sign-out pass W3.2. |
| W4 · Workspaces | W3 | All 69 workspace destinations work with fixtures and W4.21 passes. This completes Phase 23.2. |
| W5 · Integration and delivery | W4 | Contracts, test services, regression checks and delivery pass in that order. |

**Handoff after each work session** — Update the [current checkpoint](#current-checkpoint) and the checkboxes below. Record the last verified task ID, changed paths, commands and results, any remaining route IDs, blockers and the exact next action. Keep partially verified tasks unchecked. A successful build alone does not verify layout or navigation.

## W0 | Project setup

The approved stack is React, TypeScript and Vite with client-side routing. We recommend keeping the website in `web/` and the Flutter app in `mobile/` so both teams can work in parallel. Install a Node.js version that meets [Vite's requirements](https://vite.dev/guide/) and document the version in the app's setup instructions.

- [ ] **W0.1** Verify or create the app. Check `node --version`, `npm --version` and existing project files. If setup is partial, repair it in place. Confirm that the dev server starts and the page loads.

One developer handles initial setup. Run these commands from the repository root only if `web/` does not exist. If prompted to start the app automatically, skip that step and finish the commands below.

```sh
# Skip this line if a working branch is already assigned.
git switch -c web/pub-01-home
npm create vite@latest web -- --template react-ts
cd web
npm install
npm run dev
```

**For an existing checkout with a lockfile**, run `cd web`, then `npm ci` and `npm run dev`. Include `package-lock.json` in the first pull request. Document the run and test commands and the fictional demo accounts in `web/README.md`. Agree on routing and testing libraries before assigning pages.

- [ ] **W0.2** Set up the shared structure under `web/src/`. The suggested folders are `app` for routing and localization, `ui` for components, `features` for user workflows, `services` for data access and `fixtures` for sample data. Document the chosen routing and testing tools.
- [ ] **W0.3** Define CSS custom properties from [Tokens.json](design-system/Tokens.json). Use `Primary/600` for primary actions, `Text/Main` for text and `Border/Control` at `#827A96` for field boundaries per [correction D01](handoff/qa/ISSUE_REGISTER.md). Review [typography](branding/TYPOGRAPHY.md) and [component states](design-system/COMPONENT_LIBRARY.md).
- [ ] **W0.4** Copy only the [logo](branding/graduation-cap/EduSmart-Academy.svg) and [images](figma/homepage/assets/) the app needs. Preserve filename case, including `Nour.png` and `Omar.png`. Build the page with semantic headings, links and form fields. Use the full-screen SVG for visual comparison.
- [ ] **W0.5** Derive the locale from the route and set the document's `lang` and `dir` attributes. Use logical CSS properties. Preserve the orientation of the logo, photos and reference numbers. Follow the [RTL guidelines](design-system/RTL_GUIDELINES.md).

## W1 | First pull request

- [ ] **W1.1** Build [PUB-01 · Home](figma/public/01-Home.svg) with the header, menu, hero, academic stages, school overview, features, study assistant, events, admissions and footer. Check the [brand boards](figma/previews/) and use page 2 of the [approved design](figma/public/EduSmart-Review.pdf) for content.
- [ ] **W1.2** At 1440 px, use 12 columns, 96 px margins and 24 px gutters. At 360 and 390 px, use 4 columns, 20 px margins and 16 px gutters. Compare the closed and open menu with Arabic pages 1–2 and English pages 56–57 in the [390 px reference](figma/gate6/EduSmart-390.pdf).
- [ ] **W1.3** Verify that switching languages keeps the current page and that Escape closes the menu and returns focus to its trigger. Attach desktop and mobile screenshots and the result of `npm run build`. List links whose destinations are scheduled for W2.

## W2 | Public site, admissions and sign-in

A single agent follows the listed order. After W1, teammates can work on independent routes in parallel. Complete the application form before testing submission and tracking. Each route link opens the first board for that destination. See the [full index](handoff/TRACEABILITY.md#public) for other states and the [developer handoff](handoff/DEVELOPER_HANDOFF.md) for field requirements.

- [ ] **W2.1** Connect the school overview to academic stages and their details. Direct inquiries about the proposed stage to the contact form.

  [PUB-02 · About Us](figma/public/02-About.svg) · [PUB-03 · Academic Programs](figma/public/03-Academics.svg) · [PUB-04 · Academic Stage Details](figma/public/04a-Primary.svg)
- [ ] **W2.2** Explain school features and direct students to sign in before using the study assistant.

  [PUB-05 · School Features](figma/public/05-Features.svg) · [PUB-06 · AI overview](figma/public/06-Study-Assistant.svg)
- [ ] **W2.3** Implement event search, empty results, event details and contact. Restore the selected filter when users go back.

  [PUB-07 · School Events](figma/public/07-Events.svg) · [PUB-08 · Event Details](figma/public/08a-Science-Fair.svg) · [PUB-11 · Contact Us](figma/public/11-Contact.svg)
- [ ] **W2.4** Build the student, guardian, previous education, document and review steps. When switching from transfer to first enrollment, clear only the fields that no longer apply.

  [PUB-09 · Online Admission](figma/public/09-Admissions.svg) · [PUB-10 · Application](figma/public/10a-Student.svg)
- [ ] **W2.5** Prevent duplicate submissions and show a reference number. Support tracking by email and reference without signing in, including a no-match state.

  [PUB-15 · Confirmation](figma/public/15-Confirmation.svg) · [PUB-17 · Track Application](figma/public/17a-Track.svg)
- [ ] **W2.6** Test all four roles, rejected sign-in, password recovery, expired reset links and mismatched passwords.

  [PUB-12 · Login](figma/public/12a-Sign-in.svg) · [PUB-13 · Forgot Password](figma/public/13a-Request.svg) · [PUB-14 · Password Reset](figma/public/14a-Reset.svg)
- [ ] **W2.7** Build the 403, 404 and 503 pages, demo policies and return navigation.

  [PUB-16 · Errors](figma/public/16a-404.svg) · [PUB-18 · Privacy Policy](figma/public/18-Privacy.svg) · [PUB-19 · Terms & Conditions](figma/public/19-Terms.svg)

- [ ] **W2.8** **Acceptance test** — Start at `/ar/admissions/apply` as a transfer applicant. Omit the previous school certificate, correct the error and review the application. Switch languages and verify the draft survives. Submit and track the application without signing in. Test direct navigation and page reloads. Check all 19 public route IDs against the route table and verify that no W1 menu links remain disconnected.

## W3 | Shared portal layout

- [ ] **W3.1** Build role-specific navigation, the account bar, year selector, lists, cards, tables and alerts. Cover loading, empty and failure states. Use a flexible 252 px sidebar and switch to a compact menu at 768 px and below per the [responsive guidelines](design-system/RESPONSIVE_GUIDELINES.md).
- [ ] **W3.2** Verify that users cannot open routes for other roles. Clear account context on sign-out. Once the shared layout works, assign the W4 workflows in parallel.

## W4 | Role workspaces

### Administration

- [ ] **W4.1** Review the application and compare possible duplicates. Confirm capacity and guardian details before enrolling the student. Verify that the student appears once on the class roster.

  [ADM-01 · Dashboard](figma/portals/boards/A01.svg) · [ADM-06 · Admissions](figma/portals/boards/A02.svg) · [ADM-02 · Students](figma/portals/boards/A07.svg)
- [ ] **W4.2** Link parent and teacher records and open the fee ledger with a pending payment.

  [ADM-03 · Parents](figma/portals/boards/A08.svg) · [ADM-05 · Teachers](figma/portals/boards/A09.svg) · [ADM-04 · Fees Management](figma/portals/boards/A10.svg)
- [ ] **W4.3** Connect academic stages, years, classes and subjects. Check the filters after switching years.

  [ADM-08 · Educational Stages](figma/portals/boards/A12.svg) · [ADM-10 · Academic Years](figma/portals/boards/A13.svg) · [ADM-07 · Classes](figma/portals/boards/A14.svg) · [ADM-09 · Subjects](figma/portals/boards/A15.svg)
- [ ] **W4.4** Scope attendance, timetables, exams and grades to the selected year and class.

  [ADM-11 · Attendance](figma/portals/boards/A16.svg) · [ADM-12 · Timetable](figma/portals/boards/A17.svg) · [ADM-13 · Exams & Grades](figma/portals/boards/A18.svg)
- [ ] **W4.5** Build assignments, materials and meetings, including empty states.

  [ADM-14 · Assignments](figma/portals/boards/A19.svg) · [ADM-15 · Learning Materials](figma/portals/boards/A20.svg) · [ADM-16 · Online Meetings](figma/portals/boards/A21.svg)
- [ ] **W4.6** Connect announcements and calendar events to reports. Provide numerical alternatives to charts.

  [ADM-17 · Announcements](figma/portals/boards/A22.svg) · [ADM-19 · School Calendar](figma/portals/boards/A24.svg) · [ADM-18 · Reports & Analytics](figma/portals/boards/A23.svg)
- [ ] **W4.7** Test documents, accounts and permissions. Record a denied export attempt in the activity log.

  [ADM-20 · Documents](figma/portals/boards/A25.svg) · [ADM-21 · User Accounts](figma/portals/boards/A26.svg) · [ADM-22 · Roles & Permissions](figma/portals/boards/A27.svg) · [ADM-23 · Activity Logs](figma/portals/boards/A28.svg)
- [ ] **W4.8** Build support requests and settings with a review step for changes.

  [ADM-24 · Support Requests](figma/portals/boards/A29.svg) · [ADM-25 · Settings](figma/portals/boards/A30.svg)

### Teacher

- [ ] **W4.9** Open class 5A from the timetable. Mark 26 students present, one late and one absent. Review the totals before confirming.

  [TCH-01 · Dashboard](figma/portals/boards/T01.svg) · [TCH-02 · My Classes](figma/portals/boards/T02.svg) · [TCH-03 · My Students](figma/portals/boards/T03.svg) · [TCH-09 · Timetable](figma/portals/boards/T04.svg) · [TCH-04 · Attendance](figma/portals/boards/T05.svg)
- [ ] **W4.10** Save a draft, publish the assignment and grade a submission. Let the teacher return feedback separately from releasing grades.

  [TCH-05 · Assignments](figma/portals/boards/T07.svg) · [TCH-06 · Exams](figma/portals/boards/T11.svg) · [TCH-07 · Grades](figma/portals/boards/T12.svg)
- [ ] **W4.11** Link learning materials to lessons and scheduled sessions.

  [TCH-08 · Learning Materials](figma/portals/boards/T13.svg) · [TCH-10 · Online Meetings](figma/portals/boards/T14.svg) · [TCH-11 · School Calendar](figma/portals/boards/T16.svg)
- [ ] **W4.12** Review announcements, read notifications, an empty notification list, support and the teacher profile.

  [TCH-12 · Announcements](figma/portals/boards/T17.svg) · [TCH-13 · Notifications](figma/portals/boards/T18.svg) · [TCH-14 · Help & Support](figma/portals/boards/T20.svg) · [TCH-15 · Profile](figma/portals/boards/T19.svg)

### Student and study assistant

- [ ] **W4.13** Open a lesson from the timetable and return to the same course.

  [STU-01 · Dashboard](figma/portals/boards/S01.svg) · [STU-02 · My Courses](figma/portals/boards/S02.svg) · [STU-03 · Timetable](figma/portals/boards/S04.svg) · [STU-04 · Online Meetings](figma/portals/boards/S05.svg)
- [ ] **W4.14** Interrupt an upload and retry it. Verify that the student receives a single receipt and cannot see unreleased grades.

  [STU-05 · Assignments](figma/portals/boards/S07.svg) · [STU-06 · Exams & Quizzes](figma/portals/boards/S11.svg) · [STU-07 · Grades](figma/portals/boards/S12.svg) · [STU-08 · Attendance](figma/portals/boards/S13.svg)
- [ ] **W4.15** Open a lesson file and check the cited page. Ask a question the source cannot answer. Submit a wrong practice answer and retry. Verify that official grades stay unchanged.

  [STU-09 · Learning Materials](figma/portals/boards/S14.svg) · [STU-10 · AI Study Assistant](figma/portals/boards/X01.svg)
- [ ] **W4.16** Follow a notification to the correct record and navigate back.

  [STU-11 · Announcements](figma/portals/boards/S17.svg) · [STU-12 · Notifications](figma/portals/boards/S18.svg) · [STU-13 · School Calendar](figma/portals/boards/S16.svg) · [STU-14 · Help & Support](figma/portals/boards/S20.svg) · [STU-15 · Profile](figma/portals/boards/S19.svg)

### Parent

- [ ] **W4.17** Switch between Nour and Adam. Verify that Adam's view never shows Nour's receipt and that a pending payment cannot be submitted again.

  [PAR-01 · Dashboard](figma/portals/boards/P01.svg) · [PAR-02 · My Children](figma/portals/boards/P03.svg) · [PAR-03 · Fees & Payments](figma/portals/boards/P04.svg)
- [ ] **W4.18** Verify the child's identity on each academic record.

  [PAR-04 · Attendance](figma/portals/boards/P10.svg) · [PAR-05 · Grades](figma/portals/boards/P11.svg) · [PAR-06 · Assignments](figma/portals/boards/P12.svg) · [PAR-07 · Exams](figma/portals/boards/P13.svg)
- [ ] **W4.19** Match the timetable, meetings and calendar to the selected child.

  [PAR-08 · Timetable](figma/portals/boards/P14.svg) · [PAR-09 · Online Meetings](figma/portals/boards/P15.svg) · [PAR-12 · School Calendar](figma/portals/boards/P16.svg)
- [ ] **W4.20** Open Adam's fee alert and verify the account context before showing details.

  [PAR-10 · Announcements](figma/portals/boards/P17.svg) · [PAR-11 · Notifications](figma/portals/boards/P18.svg) · [PAR-13 · Help & Support](figma/portals/boards/P20.svg) · [PAR-14 · Profile](figma/portals/boards/P19.svg)

### Portal acceptance

- [ ] **W4.21** Test every workspace route in both languages using the [route table](handoff/ROUTES.csv). Walk through admission to enrollment, teacher publication to student submission, parent switching and the assistant citation flow. Verify sign-out and access denial for every role. Record any missing states.

## W5 | Contracts, integration, testing and delivery

Run relevant UI tests during W0–W4 as well. The checks below cover the integrated release.

- [ ] **W5.1** **Phase 24.1** — Agree on the [API contracts](handoff/FRONTEND_ARCHITECTURE.md) with the Flutter and backend teams. Map session fields, roles, error formats, pagination, file handling and result states to each affected route. Record missing contracts and keep the affected flows on fixtures.
- [ ] **W5.2** **Phase 24.2** — Connect authorized test endpoints as they become available. Verify server-side permissions, timeouts, retry behavior and duplicate prevention. Record which flows still use fixtures. Complete integration before release QA.
- [ ] **W5.3** Include the route ID, locale, viewport and state in each pull request. Test every destination in Arabic and English at narrow and wide widths. Review the 360, 390, 768, 1280, 1440 and 1920 px layouts. Where a mobile example is missing, review the adapted layout with the team before closing the task.
- [ ] **W5.4** Run the build, static analysis and automated tests. Check back navigation, reloads, long text, focus, keyboard controls and screen reader behavior. Use the [QA records](handoff/qa/README.md) as a baseline and verify behavior in the running app.
- [ ] **W5.5** In Phase 25, provide setup instructions for a fresh checkout, test results and known issues. Use fictional data only. Review [asset restrictions](handoff/ASSET_MANIFEST.csv) before public release.
