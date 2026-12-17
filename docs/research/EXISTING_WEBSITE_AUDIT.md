# Existing website audit

**Evidence date** 17 December 2026 · [Published demo](https://chase-sleep-04776488.figma.site/) · isolated Chrome desktop at 1440 × 1000. The public root is a Figma Make demonstration. Observations below come from rendered copy, controls, field types, visible headings, modal content and navigation outcomes. This is a UI audit, with no assertion about a production service.

## Method and limits

Walked all public header destinations, primary actions, footer policies, login assistance, application and tracking entry, English/Arabic switch, then entered the four built-in demo roles. Opened 69 primary sidebar destinations. [Inventory](FEATURE_INVENTORY.md) records each and representative controls. Checked selected dialogs, a directory no-match query and empty application validation. Used synthetic form data and four in-memory sample filenames to reach review. Stopped before application submission. No account creation, real records, saved changes, grade updates, financial actions, emailed requests or external meetings. Individual row actions, every submenu, post-submit outcomes, assistive technology and mobile behavior remain unverified.

## Public walk

Surface | Result
---|---
Header and hero | Home, About Us, Academic Programs, Features, Events and Contact Us scroll within the same root. Learn More lands at About. Apply and Apply Now replace the view with admissions. Login to Portal appears in four locations.
School overview | Hero with sample admin preview and metrics, mission and vision, three stage summaries, three-step workflow, eight feature blurbs, admission summary, events, benefits, portal prompt, footer. 1,248 students, 86 teachers, 32 classes and 94.8% attendance are illustrative.
Academics and events | Primary, Preparatory, Secondary. No public stage detail button observed. Science Fair, Parent–Teacher Meeting and First Term Examinations displayed. Clicking Science Fair did not reveal detail. No independent event route verified.
Contact and policies | Contact scrolls to example footer details in Tanta. Privacy Policy and Terms & Conditions open separate views with back controls and June 2025 copy. Demo may store changes locally. Copy disclaims real service delivery.
Language | Arabic changes navigation, major heading and direction to RTL. English eyebrow and supporting copy remained. English switch returns.
Admissions overview | Two academic years, 2026/27 and 2027/28. Grades 1–6, 7–9 and 10–12 by stage. Requirements, documents, process, FAQ, Apply Now and Track Application. Tracking asks for reference and parent email. No lookup was submitted.
Sign-in | Role cards, username or email, password, remember checkbox, back and help. Demo explicitly allows example access. Forgot password and Need Help open equivalent explanatory dialogs with dismissal. No functioning reset path shown.

## Application walk

1. Student includes English and Arabic names, birth date, gender, nationality, birthplace, optional previous school, academic year, stage and grade. Empty Continue triggers summary and inline errors.
2. Parent includes full name, relationship, email, phone, alternate phone, optional national ID, occupation and address.
3. Academic asks for previous school, grade and year, optional result and transfer flag. A previous school is required here even though optional on step one.
4. Documents lists birth certificate, parent ID, prior school certificate, photograph and optional supporting documents. Local filename placeholders, 500 KB demo limit. This is not proof of upload.
5. Review groups data under four Edit actions, includes a confirmation checkbox, Previous and Submit Application. Reference issuance, confirmation and decision statuses were not tested.

## Role observations

- **Administrator** shows Oakridge Academy, 2024–25, a 25-item workspace, help, collapse, global search and language. Quick actions for student, teacher, announcement and meeting. Counts, attendance chart, grade distribution and schedule. Students offers name/ID search, filters, bulk selection, export and 6/12/24 rows. A synthetic no-match showed zero results and Reset filters. Add Student includes class, parent, username availability, email, password confirmation, status and activation. Admissions offers applicant creation, review and detail. Logs expose prior and new values. Settings has roles and permissions tabs alongside dedicated sidebar entries.
- **Teacher** shows class count, academic average, submissions and shortcuts. Assignment directory filters subject, class and Draft/Published/Closed status. Columns include teacher, due date, submissions and actions. Create Assignment opens title, description, subject, class, due date, status, marks and local attachment with Cancel and Save. Attendance shows present, absent, late and excused.
- **Student** shows attendance, average, submitted tasks, upcoming exams, next lesson and assistant prompt. My Courses displays sample progress. View course exposes materials, assignments, exams, grades and timetable. Assistant explicitly describes prewritten examples and local files. Five subjects, prompts, text entry, send and clear were visible.
- **Parent** offers two child contexts. The landing metrics resemble the learner dashboard. Fees displayed both children despite a selected child. Annual amounts, term-level payments, overdue state, remaining balance and progress were shown. View Receipt opens receipt number, child, payment date and method, amount, balance, recorder, print, PDF and close controls. No financial operation verified.

## Cross-module evidence

Course overview provides direct links into learning tasks. Announcements and notifications include meeting actions. Admin student creation combines profile and account activation. A receipt names its child. Class, term and subject recur across staff and learner tools. Shared persistence across roles, authorization boundaries and write propagation cannot be inferred from matching sample text.
