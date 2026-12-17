# EduSmart Academy | Flutter implementation roadmap

**First pull request** — Open the home screen on a phone, display the menu and switch languages without leaving the current screen. Start with the [390 px design](figma/gate6/EduSmart-390.pdf), pages 1–2 in Arabic and 56–57 in English. Compare the result with the [360 px design](figma/gate6/EduSmart-360.pdf).

This proposed Flutter roadmap adapts the responsive web designs. The phone examples cover **23 destinations and 55 states per language**. Use them to build the first version with fictional data. The remaining destinations have desktop references only. The team still needs to agree on native app behavior and the scope of the first release.

[768 px tablet reference](figma/gate6/EduSmart-768.pdf) · [Figma files by width](figma/gate6/README.md) · [SVG archive](figma/gate6/Screen-sources.zip) · [Interaction map](figma/gate6/Interaction-map.csv) · [Web roadmap](FRONTEND_ROADMAP.md)

## M0 | Development environment

We recommend keeping the app in `mobile/` alongside the website in `web/`. Both teams can start from the design files independently. Set up the Flutter SDK and an emulator or physical device. See the [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli).

**One developer handles initial setup.** Run these commands from the repository root only if `mobile/` does not exist. The commands assume Android and iOS targets.

```sh
git switch -c mobile/pub-01-home
flutter doctor
flutter devices
flutter create --platforms=android,ios --project-name edusmart_mobile mobile
cd mobile
flutter pub get
flutter run
```

After the setup pull request merges, run `cd mobile`, then `flutter pub get` and `flutter run`. Commit the app's `pubspec.lock`. Document Flutter and Dart versions and device selection in `mobile/README.md`. Use an available Android device or emulator and a Mac with Xcode for iOS testing. Keep signing keys and distribution certificates out of Git.

- [ ] Consider using `lib/app/` for routing and localization, `lib/ui/` for theming and components, `lib/features/` for user workflows and `lib/data/` for fixtures and data sources. Agree on state management before assigning modules. Keep application and assignment drafts alive when their screens close.
- [ ] Map the [design tokens](design-system/Tokens.json) to `ThemeData` and shared styles. Match the background `#F5F3FF`, text `#170D30`, primary action `#7041E6` and corrected field border `#827A96`. Review the [component library](design-system/COMPONENT_LIBRARY.md) for default, loading, disabled and error states.
- [ ] Prepare Arabic and English ARB localization files. Register only the assets in use in `pubspec.yaml`. Add SVG support for the [logo](branding/graduation-cap/EduSmart-Academy.svg) and use the [original images](figma/homepage/assets/). Obtain licensed [font files](branding/TYPOGRAPHY.md) and include their notices. Use Alexandria for Arabic, Fraunces for English headings and Plus Jakarta Sans for the rest of the English interface.
- [ ] Build scrollable, accessible and interactive widgets. Keep full SVG and PDF boards in the documentation for comparison. Bundle only individual assets with the app.

## M1 | First screen and repeatable test

1. Extract the [screen archive](figma/gate6/Screen-sources.zip) outside the app directory. Open `390/AR-home.svg`, `390/AR-menu.svg` and their English equivalents, `390/EN-home.svg` and `390/EN-menu.svg`. Use the same filenames under `360/` and `768/` to test other widths.
2. Build the header, logo, language switch, menu, home content and cards. Start with 20-unit margins, 16-unit gutters and four columns on phones. Switch to eight columns and 32-unit margins on tablets. Treat the values as logical pixels and adapt to available space with `SafeArea` and `LayoutBuilder`.
3. Filter [Interaction-map.csv](figma/gate6/Interaction-map.csv) by `Width=390` and `Frame=AR-home`. Use `Target` to identify each destination. Size touch targets around the rendered controls. The coordinates in the file refer to the design board.
4. Test `AR-home → AR-menu → EN-menu → EN-home` using Back for the last step, then reopen the menu. Verify the reading direction and menu state after switching languages. Attach screenshots at 360 and 390 px, a widget test for returning home and a list of links deferred to M2.

## Screen index

Page numbers match the [390 px phone PDF](figma/gate6/EduSmart-390.pdf) and the [360 px](figma/gate6/EduSmart-360.pdf) and [768 px](figma/gate6/EduSmart-768.pdf) editions. Select a route ID to open the desktop content reference. In the archive, prefix each state name with the language code. For example, the `guardian` state in the application flow appears on page 10 in Arabic and page 65 in English.

| Step | Destination and content reference | States in page order | AR pages | EN pages |
| --- | --- | --- | --- | --- |
| M1 | [PUB-01 · Home](figma/public/01-Home.svg) | `home` · `menu` | 1–2 | 56–57 |
| M2 | [PUB-03 · Academic Programs](figma/public/03-Academics.svg) | `academics` | 3 | 58 |
| M2 | [PUB-07 · School Events](figma/public/07-Events.svg) | `events` | 4 | 59 |
| M2 | [PUB-08 · Event Details](figma/public/08a-Science-Fair.svg) | `fair` | 5 | 60 |
| M2 | [PUB-11 · Contact Us](figma/public/11-Contact.svg) | `contact` · `sent` | 6–7 | 61–62 |
| M2 | [PUB-09 · Online Admission](figma/public/09-Admissions.svg) | `apply` | 8 | 63 |
| M2 | [PUB-10 · Application](figma/public/10a-Student.svg) | `student` · `guardian` · `grade` · `documents` · `invalid` · `ready` · `review` | 9–15 | 64–70 |
| M2 | [PUB-15 · Confirmation](figma/public/15-Confirmation.svg) | `thanks` | 16 | 71 |
| M2 | [PUB-17 · Track Application](figma/public/17a-Track.svg) | `track` · `status` | 17–18 | 72–73 |
| M3 | [PUB-12 · Login](figma/public/12a-Sign-in.svg) | `login` · `adminLogin` · `teacherLogin` · `learnerLogin` · `denied` · `parentLogin` | 19–24 | 74–79 |
| M3 | [PUB-13 · Forgot Password](figma/public/13a-Request.svg) | `reset` · `email` | 25–26 | 80–81 |
| M4 | [ADM-01 · Dashboard](figma/portals/boards/A01.svg) | `adminNav` · `admin` | 27–28 | 82–83 |
| M4 | [ADM-06 · Admissions](figma/portals/boards/A02.svg) | `compare` · `place` | 29–30 | 84–85 |
| M4 | [ADM-02 · Students](figma/portals/boards/A07.svg) | `roster` | 31 | 86 |
| M4 | [TCH-01 · Dashboard](figma/portals/boards/T01.svg) | `teacherNav` · `teacher` | 32–33 | 87–88 |
| M4 | [TCH-04 · Attendance](figma/portals/boards/T05.svg) | `register` · `recorded` | 34–35 | 89–90 |
| M4 | [TCH-05 · Assignments](figma/portals/boards/T07.svg) | `task` · `publish` | 36–37 | 91–92 |
| M4 | [STU-01 · Dashboard](figma/portals/boards/S01.svg) | `learnerNav` · `learner` | 38–39 | 93–94 |
| M4 | [STU-05 · Assignments](figma/portals/boards/S07.svg) | `submit` · `offline` · `submitted` | 40–42 | 95–97 |
| M4 | [STU-10 · AI Study Assistant](figma/portals/boards/X01.svg) | `chat` · `source` · `unsupported` · `quiz` · `quizWrong` · `quizGood` | 43–48 | 98–103 |
| M4 | [PAR-02 · My Children](figma/portals/boards/P03.svg) | `parentNav` | 49 | 104 |
| M4 | [PAR-01 · Dashboard](figma/portals/boards/P01.svg) | `parent` · `adam` | 50–51 | 105–106 |
| M4 | [PAR-03 · Fees & Payments](figma/portals/boards/P04.svg) | `pending` · `failed` · `payment` · `receipt` | 52–55 | 107–110 |

## M2 | Explore the school and apply

- [ ] Navigate from the home screen to academic programs. From events, open the science fair, send a contact inquiry, show confirmation and return home. Test Back with the keyboard open.
- [ ] Implement `apply → student → guardian → grade → documents`. Use the [full application fields](handoff/DEVELOPER_HANDOFF.md#admission-fields) in a single column. Preserve the draft and revalidate transfer fields when the enrollment type changes.
- [ ] Omit the transfer certificate and test `invalid → ready → review → thanks`. Display the reference once. From `track`, check the application status using an email address and reference without signing in. Verify that entries survive a language change and errors remain visible above the keyboard.

## M3 | Sign-in and navigation

- [ ] Route each role to its workspace. Test `learnerLogin → denied → learner` by retrying with a fictional account. Keep the identifier and clear the password after rejection. Implement `reset → email → login` for account recovery.
- [ ] Open the role menu from its dashboard and use Back. Clear navigation history and role context on sign-out. Verify that Back cannot reveal a previous account's screen.
- [ ] Build record cards showing the name, ID, status and action. Handle loading, empty results, errors and retries. The team can then split the M4 workflows across developers.

## M4 | Portal workflows

- [ ] **Administration** — From `admin`, compare both records, check guardian details and capacity, then confirm placement. Verify that `roster` lists the student once. Review the [admissions details](figma/portals/boards/A03.svg).
- [ ] **Teacher** — From `teacher`, open `register` and display the `recorded` summary. Count absences and late arrivals separately. Publish an assignment from `task` and confirm that students cannot see the draft before publication.
- [ ] **Student** — Test `submit → offline → submitted`. Resume the same attempt after an upload failure and show one receipt. Return to the course with the selected file intact.
- [ ] **Study assistant** — From `chat`, open `source` and return. Test `unsupported` when the source lacks evidence. Follow `quiz → quizWrong → quiz → quizGood` and verify that official grades stay unchanged.
- [ ] **Parent** — From `parentNav`, switch between Nour and Adam. Review Nour's pending payment and earlier receipt, then Adam's failed payment. Review the retry details and cancel. Verify the child ID throughout and keep all payments simulated.

## M5 | Additional mobile destinations

The [design index](handoff/TRACEABILITY.md) lists the remaining **65 destinations**. Filter [ROUTES.csv](handoff/ROUTES.csv) by `Coverage = Desktop only`. Treat these as candidates for mobile adaptation. Prioritize them with the project owner before including them in the first release.

- [Public site and sign-in](handoff/TRACEABILITY.md#public) (8) — `PUB-02`, `PUB-04`, `PUB-05`, `PUB-06`, `PUB-14`, `PUB-16`, `PUB-18`, `PUB-19`.
- [Administration](handoff/TRACEABILITY.md#admin) (22) — `ADM-03`, `ADM-04`, `ADM-05`, `ADM-07`, `ADM-08`, `ADM-09`, `ADM-10`, `ADM-11`, `ADM-12`, `ADM-13`, `ADM-14`, `ADM-15`, `ADM-16`, `ADM-17`, `ADM-18`, `ADM-19`, `ADM-20`, `ADM-21`, `ADM-22`, `ADM-23`, `ADM-24`, `ADM-25`.
- [Teacher](handoff/TRACEABILITY.md#teacher) (12) — `TCH-02`, `TCH-03`, `TCH-06`, `TCH-07`, `TCH-08`, `TCH-09`, `TCH-10`, `TCH-11`, `TCH-12`, `TCH-13`, `TCH-14`, `TCH-15`.
- [Student](handoff/TRACEABILITY.md#student) (12) — `STU-02`, `STU-03`, `STU-04`, `STU-06`, `STU-07`, `STU-08`, `STU-09`, `STU-11`, `STU-12`, `STU-13`, `STU-14`, `STU-15`.
- [Parent](handoff/TRACEABILITY.md#parent) (11) — `PAR-04`, `PAR-05`, `PAR-06`, `PAR-07`, `PAR-08`, `PAR-09`, `PAR-10`, `PAR-11`, `PAR-12`, `PAR-13`, `PAR-14`.

For each selected destination, open the full boards and list its fields and actions. Adapt tables to cards and review scrolling, menus and back navigation. Attach proposed layouts at 360 px in Arabic and 390 px in English. Record any mobile-specific decisions. A useful first example is [setting a new password](figma/public/14a-Reset.svg) after the recovery email, including the [expired link state](figma/public/14c-Expired.svg).

## M6 | Testing and delivery

- [ ] Check [text direction](design-system/RTL_GUIDELINES.md) at 360, 390 and 768 px with larger text. Use `EdgeInsetsDirectional` and `AlignmentDirectional`. Isolate email addresses, `ADM-2026-015` and equations as left-to-right text. Preserve the orientation of photos and the logo. Check screen reader labels and aim for touch targets of 48 × 48 logical pixels on phones.
- [ ] Test Back, language changes, leaving and returning to the app while filling out a form, and network loss during submission. Check whether the keyboard covers any controls. Report emulator and physical device results separately.
- [ ] Run `flutter analyze` and `flutter test` from the app directory. Add navigation tests for the workflows above. Include the route ID, state, device, viewport, language, comparison screenshot and test results in each pull request.
- [ ] Agree with the web and backend teams on record IDs, permissions, error formats, uploads and pending states. Start with fictional data and switch to test services when available. Keep real personal data and production keys out of the app.
- [ ] Deliver instructions for a fresh checkout, a demo build for each tested platform, and a list of known issues and deferred destinations. Review [image and logo restrictions](handoff/ASSET_MANIFEST.csv) before public distribution.
