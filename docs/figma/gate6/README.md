# EduSmart Academy | Responsive bilingual prototype

17 December 2026 · Gate 6 approved

[Start at 390 px](EduSmart-390.pdf) · [Tablet](EduSmart-768.pdf) · [Desktop](EduSmart-1440.pdf) · [Interaction map](Interaction-map.csv) · [Checks and limitations](QA.md)

Open a PDF in a reader that supports internal links. Choose fit to width for long pages. Use the English or Arabic control in the header to switch language without resetting the screen. The cap logo returns home in public views. Inside a workspace, use the role menu to return to the overview or sign out. The local .fig files carry native interaction records intended for Figma import. Cloud links open the visual comparison only.

## Source files

[Download the SVG boards](Screen-sources.zip) for the 660 individual frame exports. Each folder is named by width. Filenames use the language and frame key, for example 390/AR-guardian.svg. Use the linked PDFs for visual review and the .fig files for editable layers. [The screen audit](../../handoff/qa/SCREEN_CHECKS.csv) records the archive paths and hashes.

## Size matrix

| Width | Linked PDF | Local .fig | Figma home pair | Figma Arabic | Figma English |
| --- | --- | --- | --- | --- | --- |
| 360 | [Open](EduSmart-360.pdf) | [Import](EduSmart-360.fig) | [Compare](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-4613) | [RTL](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-4792) | [LTR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-7008) |
| 390 | [Open](EduSmart-390.pdf) | [Import](EduSmart-390.fig) | [Compare](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-2) | [RTL](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-181) | [LTR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-2397) |
| 768 | [Open](EduSmart-768.pdf) | [Import](EduSmart-768.fig) | [Compare](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-9224) | [RTL](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-9403) | [LTR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-11667) |
| 1280 | [Open](EduSmart-1280.pdf) | [Import](EduSmart-1280.fig) | [Compare](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-20050) | [RTL](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-20245) | [LTR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-23207) |
| 1440 | [Open](EduSmart-1440.pdf) | [Import](EduSmart-1440.fig) | [Compare](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-13931) | [RTL](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-14126) | [LTR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-17088) |
| 1920 | [Open](EduSmart-1920.pdf) | [Import](EduSmart-1920.fig) | [Compare](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-26169) | [RTL](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-26364) | [LTR](https://www.figma.com/design/1NHOFslVNfwuIYHwb91HPK?node-id=1-29326) |

## Suggested review paths

- **Apply.** Home → Apply now → New application → student → guardian → placement → documents. Review without a previous report. Add the missing report, review and submit. Follow ADM-2026-015 to Under review. Switch languages at guardian details and check the preserved email.
- **Visit and contact.** Home → School events → Science fair → Ask about visiting → Send inquiry. Use the logo to return home. On small screens the top menu exposes all destinations.
- **Sign in.** Choose Portal login. Forgot password opens a request and confirmation. The student path deliberately shows a failed attempt before the retry reaches the dashboard. Other roles open their day directly after sign-in.
- **Admin.** Review the application → compare possible duplicate → confirm placement → class roster. Check that the mobile cards preserve IDs and the desktop table puts the student column at the reading edge.
- **Teacher.** Take attendance → review totals → confirm. Use the assignments action to inspect the draft, publish and return. Check the separate late and absent totals.
- **Learner.** Open the task → submit → recover from upload failure → receipt → study assistant. Inspect page 3, try the unsupported exam question, then answer the quiz incorrectly and retry. The correct choice returns to the course dashboard.
- **Parent.** Switch between Nour and Adam. Nour has a pending payment and an earlier receipt. Adam has a failed payment. Review retry details and cancel. No transaction is sent.
- **Language and size.** Compare AR and EN at 360 px, then 768 and 1440. Verify content order, preserved photography, the language switch, field labels, date direction, course numbers and grade charts. Use the 1920 and 1280 sets to inspect spacing.

## Screen lookup

PDF page numbers apply to all six widths. Arabic opens first. The role names in this index match the frame identifiers.

| Screen | Arabic | English |
| --- | --- | --- |
| home | 1 | 56 |
| menu | 2 | 57 |
| academics | 3 | 58 |
| events | 4 | 59 |
| fair | 5 | 60 |
| contact | 6 | 61 |
| sent | 7 | 62 |
| apply | 8 | 63 |
| student | 9 | 64 |
| guardian | 10 | 65 |
| grade | 11 | 66 |
| documents | 12 | 67 |
| invalid | 13 | 68 |
| ready | 14 | 69 |
| review | 15 | 70 |
| thanks | 16 | 71 |
| track | 17 | 72 |
| status | 18 | 73 |
| login | 19 | 74 |
| adminLogin | 20 | 75 |
| teacherLogin | 21 | 76 |
| learnerLogin | 22 | 77 |
| denied | 23 | 78 |
| parentLogin | 24 | 79 |
| reset | 25 | 80 |
| email | 26 | 81 |
| adminNav | 27 | 82 |
| admin | 28 | 83 |
| compare | 29 | 84 |
| place | 30 | 85 |
| roster | 31 | 86 |
| teacherNav | 32 | 87 |
| teacher | 33 | 88 |
| register | 34 | 89 |
| recorded | 35 | 90 |
| task | 36 | 91 |
| publish | 37 | 92 |
| learnerNav | 38 | 93 |
| learner | 39 | 94 |
| submit | 40 | 95 |
| offline | 41 | 96 |
| submitted | 42 | 97 |
| chat | 43 | 98 |
| source | 44 | 99 |
| unsupported | 45 | 100 |
| quiz | 46 | 101 |
| quizWrong | 47 | 102 |
| quizGood | 48 | 103 |
| parentNav | 49 | 104 |
| parent | 50 | 105 |
| adam | 51 | 106 |
| pending | 52 | 107 |
| failed | 53 | 108 |
| payment | 54 | 109 |
| receipt | 55 | 110 |
