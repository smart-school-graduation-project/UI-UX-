# Feature inventory | Observed controls

17 December 2026 · [EduSmart demo](https://chase-sleep-04776488.figma.site/) · Chrome desktop, English. Each row represents a sidebar destination opened with its demo role. Controls are a sample of visible labels and semantic table headers. Action labels do not establish a working integration. A dash means no example captured. A select may be a filter, date context or child picker. Detail checks and limitations are in [the audit](EXISTING_WEBSITE_AUDIT.md).

## Administrator · 25 destinations

Destination | Visible action examples | Input examples | Table headers observed
---|---|---|---
Dashboard | Add Student · Add Teacher · Create Announcement · Online Meetings | select | Subject / Class · Teacher · Time · Status
Students | Add Student · Export · Select this page · Select Olivia Rhye | Search by name or student ID… · multiple selects | · Student · Class · Parent · Phone · Attendance · Status · Actions
Parents | Export · Add New Parent · Robert Rhye · Actions for Robert Rhye | Name, ID, email, or phone… · multiple selects | Parent Name · Parent ID · Email · Phone Number · Linked Children · Relationship · Account Status · Registration Date · Actions
Fees Management | Fees Dashboard · Fee Structures · Assign Fees · Student Fees Records · Payment Management · Payment History · Outstanding Fees · Financial Reports | — | —
Teachers | Add Teacher · James Wilson · View James Wilson · Edit James Wilson | Search name, ID, or email… · multiple selects | Teacher · Contact · Assigned subjects · Assigned classes · Students · Status · Actions
Admissions | Add Applicant · View Details · Review | Name or reference number… · multiple selects | Applicant · Application ID · Academic Year · Stage · Grade · Applied Date · Status · Actions
Classes | Add Class · Clear filters · Grade 9 – A · View class | Class, teacher, or classroom… · multiple selects | —
Educational Stages | Manage Stage | — | —
Subjects | Add Subject · Mathematics · View MAT-09 · Edit MAT-09 | Search name or code… · multiple selects | Subject · Grade · Assigned teacher · Classes · Students · Status · Actions
Academic Years | Create Academic Year · Edit · Archive · Activate | — | Academic Year · Start Date · End Date · First Term · Second Term · Status · Actions
Attendance | Administrator · Teacher · QR attendance · Save Attendance | date · multiple selects · Search name or student ID… | Date · Student · Status · Check-in · Recorded by · Last updated
Timetable | Add Lesson · Clear filters · ← Previous week · Current week | multiple selects | —
Exams & Grades | List · Calendar · Grades · Create exam | Search examinations… · multiple selects | Exam · Subject / Class · Teacher · Date / Time · Duration · Status · Actions
Assignments | Create assignment · Quadratic equations worksheet · View Quadratic equations worksheet · Edit Quadratic equations worksheet | Search assignments… · multiple selects | Assignment · Subject / Class · Teacher · Due date · Submissions · Status · Actions
Learning Materials | Upload material · View resource · Edit Algebra revision guide · Delete Algebra revision guide | Search learning materials… · multiple selects | —
Online Meetings | Create Online Meeting · View · Edit · Cancel | — | Meeting Title · Subject · Class · Date · Time · Platform · Status · Actions
Announcements | Create announcement · View details · Edit Parent–teacher conferences · Delete Parent–teacher conferences | Search announcements… · multiple selects | —
Reports & Analytics | — | — | —
School Calendar | Create Event · Edit · Delete | select | —
Documents | Upload Document · Download | Record, owner, or category… · select | Document ID · Record · Category · Document · Upload Status · Date · Actions
User Accounts | Reset Password · Deactivate Account · Permissions | — | User · Role · Email · Status · Actions
Roles & Permissions | School Profile · Academic Year · Users & Roles · Permissions | — | Capability · Administrator · Teacher · Student · Parent
Activity Logs | Export PDF / Print | User, action, or record… · select | User · Action · Related Record · Date & Time · Previous Value · New Value
Support Requests | Submit Support Request | multiple selects | Request ID · Requester · Role · Subject · Category · Date · Status · Actions
Settings | School Profile · Academic Year · Users & Roles · Permissions | text · text · email · text | —

## Teacher · 15 destinations

Destination | Visible action examples | Input examples | Table headers observed
---|---|---|---
Dashboard | Take Attendance · Create Assignment · Create Exam · Enter Grades | — | —
My Classes | View class | — | —
My Students | View | Search by name… · select | —
Attendance | QR attendance concept · Mark All Present · Present · Absent | date | Student · Attendance status
Assignments | Create assignment · Quadratic equations worksheet · View Quadratic equations worksheet · Edit Quadratic equations worksheet | Search assignments… · multiple selects | Assignment · Subject / Class · Teacher · Due date · Submissions · Status · Actions
Exams | List · Calendar · Grades · Create exam | Search examinations… · multiple selects | Exam · Subject / Class · Teacher · Date / Time · Duration · Status · Actions
Grades | Enter grade | Search student, exam, or subject… · select | Student · Subject / Exam · Score · Percentage · Grade · Feedback · Action
Learning Materials | Upload material · View resource · Edit Algebra revision guide · Delete Algebra revision guide | Search learning materials… · multiple selects | —
Timetable | ← Previous · Current week · Next → · Week | — | —
Online Meetings | Create Online Meeting · View · Edit · Cancel | — | Meeting Title · Subject · Class · Date · Time · Platform · Status · Actions
School Calendar | — | select | —
Announcements | View Meeting · Create announcement · View details · Previous | Search announcements… · multiple selects | —
Notifications | View Meeting · Mark all read · Open · Mark read | checkbox | —
Help & Support | Submit Support Request · View Details | — | Request ID · Requester · Role · Subject · Category · Date · Status · Actions
Profile | Notifications · Security · Save profile | text · email · text | —

## Student · 15 destinations

Destination | Visible action examples | Input examples | Table headers observed
---|---|---|---
Dashboard | View timetable · View assignments · View grades · View notifications | — | —
My Courses | View course | — | —
Timetable | ← Previous · Current week · Next → · Week | — | —
Online Meetings | Upcoming · Live Now · Completed · Cancelled | — | —
Assignments | Quadratic equations worksheet · View Quadratic equations worksheet · To Kill a Mockingbird — essay · View To Kill a Mockingbird — essay | Search assignments… · multiple selects | Assignment · Subject / Class · Teacher · Due date · Submissions · Status · Actions
Exams & Quizzes | List · Calendar · Grades · Algebra mid-term examination | Search examinations… · multiple selects | Exam · Subject / Class · Teacher · Date / Time · Duration · Status · Actions
Grades | — | Search student, exam, or subject… · select | Student · Subject / Exam · Score · Percentage · Grade · Feedback
Attendance | ← · This month · → | — | —
Learning Materials | View resource · Previous · Next | Search learning materials… · multiple selects | —
AI Study Assistant | Clear conversation · Explain this topic to me. · Summarize my lesson. · Generate 10 MCQ questions. | select · file · Type your question… | —
Announcements | View Meeting · View details · Previous · Next | Search announcements… · multiple selects | —
Notifications | View Meeting · Mark all read · Open · Mark read | checkbox | —
School Calendar | — | select | —
Help & Support | Submit Support Request · View Details | — | Request ID · Requester · Role · Subject · Category · Date · Status · Actions
Profile | Notifications · Security · Save profile | text · email · text | —

## Parent · 14 destinations

Destination | Visible action examples | Input examples | Table headers observed
---|---|---|---
Dashboard | View attendance · View grades · View notifications · View timetable → | select | —
My Children | View child overview | select | —
Fees & Payments | View Receipt · Download Receipt · Print Receipt | select | Receipt Number · Payment Date · Academic Term · Amount Paid · Payment Method · Status · Actions
Attendance | ← · This month · → | select | —
Grades | — | select · Search student, exam, or subject… · select | Student · Subject / Exam · Score · Percentage · Grade · Feedback
Assignments | Quadratic equations worksheet · View Quadratic equations worksheet · To Kill a Mockingbird — essay · View To Kill a Mockingbird — essay | select · Search assignments… · multiple selects | Assignment · Subject / Class · Teacher · Due date · Submissions · Status · Actions
Exams | List · Calendar · Grades · Algebra mid-term examination | select · Search examinations… · multiple selects | Exam · Subject / Class · Teacher · Date / Time · Duration · Status · Actions
Timetable | ← Previous · Current week · Next → · Week | select | —
Online Meetings | Upcoming · Live Now · Completed · Cancelled | select | —
Announcements | View details · Previous · Next | select · Search announcements… · multiple selects | —
Notifications | Mark all read · Open · Mark read | select · checkbox | —
School Calendar | — | multiple selects | —
Help & Support | Submit Support Request · View Details | select | Request ID · Requester · Role · Subject · Category · Date · Status · Actions
Profile | Notifications · Security · Save profile | select · text · email · text | —

## Requirement deltas

- Preserve role modules above. The child selector is contextual, not a fifteenth parent destination. Admin fees includes definitions, assignment, per-student records, payments, history, outstanding items and financial reports.
- Keep public tracking and both policy pages alongside the requested new pages. See [page inventory](../ux/PAGE_INVENTORY.md).
- Extend discovery with Kindergarten only after eligibility, grade structure and documents are confirmed. Retain Primary, Preparatory and Secondary as the observed set.
- Treat password recovery, real payments, authenticated accounts, persistent upload, live messaging and cross-device continuity as future requirements. The demo explicitly disclaims these services.
- Student AI has a subject picker, local file control, example prompts, entry, send and clear. Real content extraction, citations, adaptive explanations, recommendations and performance analysis require independent design and verification.
- Preserve exam views and meeting states. Delivery of live examinations and calls was not verified. QR attendance is labeled as a concept for teachers.
