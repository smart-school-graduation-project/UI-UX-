# EduSmart Academy | خطة تنفيذ الويب

**ابدأ بـ `PUB-01`.** المطلوب في أول طلب دمج هو فتح الرئيسية على `/en` و`/ar`، تغيير اللغة، وفتح القائمة وإغلاقها على الموبايل. المرحلة التالية تبدأ من روابط القائمة. لا توجد حاليًا ملفات تطبيق تحتاج إلى تشغيل.

[الرئيسية 1440](figma/public/01-Home.svg) · [الموبايل 360](figma/gate6/EduSmart-360.pdf) · [فهرس اللوحات](handoff/TRACEABILITY.md) · [المسارات](handoff/ROUTES.csv) · [معمارية الويب](handoff/FRONTEND_ARCHITECTURE.md) · [خطة Flutter](FLUTTER_ROADMAP.md)

## W0 | تجهيز المشروع

التقنيات المعتمدة هي React وTypeScript وVite مع توجيه داخل المتصفح. نقترح وضع الويب في `web/` وتطبيق Flutter في `mobile/` ليتحرك الفريقان بالتوازي. ثبّت إصدار Node.js المتوافق مع [متطلبات Vite](https://vite.dev/guide/) وسجّل الإصدار في تعليمات التطبيق.

**أول مطوّر فقط** ينفذ الأوامر التالية من جذر نسخة Git إذا لم يكن مجلد `web/` موجودًا. عند السؤال عن التشغيل التلقائي، اختر تخطيه وأكمل الأوامر.

```sh
git switch -c web/pub-01-home
npm create vite@latest web -- --template react-ts
cd web
npm install
npm run dev
```

**بعد دمج التأسيس** شغّل `cd web` ثم `npm ci` و`npm run dev`. ضمّن `package-lock.json` في أول طلب دمج. سجّل في `web/README.md` أوامر التشغيل والاختبار الفعلية وأسماء حسابات العرض الوهمية. اختاروا مكتبة التوجيه والاختبارات مرة واحدة قبل توزيع الصفحات.

- [ ] ابدأ داخل `web/src/` بمجلدات `app` للتوجيه واللغة، `ui` للمكونات، `features` للوظائف، `services` لقراءة البيانات، و`fixtures` للبيانات الوهمية. يمكن تعديل التقسيم حسب اتفاق الفريق.
- [ ] عرّف متغيرات CSS من [Tokens.json](design-system/Tokens.json). استخدم `Primary/600` للأكشن الأساسي، و`Text/Main` للنص، و`Border/Control` بقيمة `#827A96` للحقول وفق [تصحيح D01](handoff/qa/ISSUE_REGISTER.md). راجع [الخطوط](branding/TYPOGRAPHY.md) و[حالات المكونات](design-system/COMPONENT_LIBRARY.md).
- [ ] انقل فقط ما تحتاجه من [الشعار](branding/graduation-cap/EduSmart-Academy.svg) و[الصور](figma/homepage/assets/) إلى أصول التطبيق. انسخ الصور بأسمائها الصحيحة مثل `Nour.png` و`Omar.png`. ابنِ عناصر الصفحة كعناوين وروابط وحقول حقيقية. ملف SVG الكامل مرجع للمقارنة.
- [ ] اربط اللغة بالمسار وبخصائص `lang` و`dir` في المستند. استخدم خصائص CSS المنطقية. حافظ على اتجاه الشعار والصور والأرقام المرجعية. راجع [قواعد RTL](design-system/RTL_GUIDELINES.md).

## W1 | أول طلب دمج

- [ ] نفّذ [PUB-01 · Home](figma/public/01-Home.svg) بالترويسة والقائمة، المقدمة، المراحل، المدرسة والمزايا، المساعد، الفعاليات، التقديم والتذييل. استخدم [صور الهوية](figma/previews/) لتأكيد الهوية و[الصفحة المعتمدة](figma/public/EduSmart-Review.pdf) ص 2 لتفاصيل المحتوى.
- [ ] عند 1440 استخدم 12 عمودًا وهوامش 96 وفواصل 24. عند 360 و390 استخدم 4 أعمدة وهوامش 20 وفواصل 16. قارن القائمة المغلقة والمفتوحة بصفحتي 1 و2 بالعربي و56 و57 بالإنجليزي في [مرجع 390](figma/gate6/EduSmart-390.pdf).
- [ ] تأكد أن التحويل بين اللغتين يحافظ على الصفحة، وأن زر Escape يغلق القائمة ويعيد التركيز إلى الزر. أرفق صورًا للعرضين ونتيجة `npm run build`. سجّل أي رابط تنتظر وجهته التنفيذ في W2.

## W2 | الموقع العام والتقديم والدخول

بعد W1 يمكن توزيع مجموعات W2 بالتوازي. كل رابط في المهام يفتح أول لوحة للوجهة. راجع [الفهرس الكامل](handoff/TRACEABILITY.md#public) لباقي الحالات و[دليل التنفيذ](handoff/DEVELOPER_HANDOFF.md) لتفاصيل الحقول.

- [ ] اربط تعريف المدرسة بالمراحل والتفاصيل. المرحلة المقترحة تفتح الاستفسار.

  [PUB-02 · About Us](figma/public/02-About.svg) · [PUB-03 · Academic Programs](figma/public/03-Academics.svg) · [PUB-04 · Academic Stage Details](figma/public/04a-Primary.svg)
- [ ] اشرح المزايا، ووجّه الطالب لتسجيل الدخول قبل استخدام المساعد.

  [PUB-05 · School Features](figma/public/05-Features.svg) · [PUB-06 · AI overview](figma/public/06-Study-Assistant.svg)
- [ ] نفّذ البحث وحالة غياب النتائج وفتح الفعالية والتواصل. استعد الفلتر عند الرجوع.

  [PUB-07 · School Events](figma/public/07-Events.svg) · [PUB-08 · Event Details](figma/public/08a-Science-Fair.svg) · [PUB-11 · Contact Us](figma/public/11-Contact.svg)
- [ ] نفّذ خطوات الطالب، ولي الأمر، التعليم السابق، الملفات والمراجعة. بدّل من التحويل إلى أول التحاق وتحقق من مسح البيانات غير اللازمة فقط.

  [PUB-09 · Online Admission](figma/public/09-Admissions.svg) · [PUB-10 · Application](figma/public/10a-Student.svg)
- [ ] امنع الإرسال مرتين، ثم اعرض مرجعًا ومتابعة مستقلة بالبريد والمرجع، مع حالة عدم التطابق.

  [PUB-15 · Confirmation](figma/public/15-Confirmation.svg) · [PUB-17 · Track Application](figma/public/17a-Track.svg)
- [ ] اختبر الأدوار الأربعة، رفض الدخول، الاستعادة، الرابط المنتهي وعدم تطابق كلمتي المرور.

  [PUB-12 · Login](figma/public/12a-Sign-in.svg) · [PUB-13 · Forgot Password](figma/public/13a-Request.svg) · [PUB-14 · Password Reset](figma/public/14a-Reset.svg)
- [ ] جهّز صفحات 403 و404 و503 وسياسات العرض وطرق الرجوع.

  [PUB-16 · Errors](figma/public/16a-404.svg) · [PUB-18 · Privacy Policy](figma/public/18-Privacy.svg) · [PUB-19 · Terms & Conditions](figma/public/19-Terms.svg)

**اختبار الخروج** — ابدأ من `/ar/admissions/apply` كطالب محوّل، اترك شهادة المدرسة السابقة فارغة، صحّح الخطأ وراجع الطلب. غيّر اللغة وتحقّق من بقاء المسودة، ثم تابع حالة الطلب دون تسجيل دخول. اختبر فتح الرابط مباشرة وإعادة تحميله.

## W3 | الهيكل المشترك للبوابات

ابدأ بعد اكتمال W2. ابنِ قائمة حسب الدور وشريط الحساب ومحدد السنة والقوائم والبطاقات والجداول والتنبيهات وحالات التحميل والفراغ والفشل. استخدم شريطًا جانبيًا مرنًا بعرض 252، وقائمة مختصرة عند 768 فأقل حسب [قواعد العرض](design-system/RESPONSIVE_GUIDELINES.md). اختبر منع فتح مسار دور مختلف، وامسح سياق الحساب عند الخروج. بعدها يمكن توزيع مجموعات W4 على مطوّرين مختلفين.

## W4 | لوحات العمل

### الإدارة

- [ ] راجِع الطلب وقارن السجلات وأكد السعة وولي الأمر قبل إنشاء قيد واحد وإظهاره في الفصل.

  [ADM-01 · Dashboard](figma/portals/boards/A01.svg) · [ADM-06 · Admissions](figma/portals/boards/A02.svg) · [ADM-02 · Students](figma/portals/boards/A07.svg)
- [ ] اربط أولياء الأمور والمدرسين، وافتح سجل الرسوم مع حالة الدفع المعلق.

  [ADM-03 · Parents](figma/portals/boards/A08.svg) · [ADM-05 · Teachers](figma/portals/boards/A09.svg) · [ADM-04 · Fees Management](figma/portals/boards/A10.svg)
- [ ] اربط المراحل والسنة والفصول والمواد، وتحقق من الفلاتر بعد تغيير السنة.

  [ADM-08 · Educational Stages](figma/portals/boards/A12.svg) · [ADM-10 · Academic Years](figma/portals/boards/A13.svg) · [ADM-07 · Classes](figma/portals/boards/A14.svg) · [ADM-09 · Subjects](figma/portals/boards/A15.svg)
- [ ] اربط الحضور والجدول والامتحانات والدرجات بالسنة والفصل.

  [ADM-11 · Attendance](figma/portals/boards/A16.svg) · [ADM-12 · Timetable](figma/portals/boards/A17.svg) · [ADM-13 · Exams & Grades](figma/portals/boards/A18.svg)
- [ ] نفّذ الواجبات والمواد والاجتماعات، مع حالات غياب المحتوى.

  [ADM-14 · Assignments](figma/portals/boards/A19.svg) · [ADM-15 · Learning Materials](figma/portals/boards/A20.svg) · [ADM-16 · Online Meetings](figma/portals/boards/A21.svg)
- [ ] اربط الإعلان والتقويم بالتقارير وقدّم بديلًا رقميًا للمخططات.

  [ADM-17 · Announcements](figma/portals/boards/A22.svg) · [ADM-19 · School Calendar](figma/portals/boards/A24.svg) · [ADM-18 · Reports & Analytics](figma/portals/boards/A23.svg)
- [ ] اختبر الملفات والحسابات والصلاحيات وسجل محاولة تصدير مرفوضة.

  [ADM-20 · Documents](figma/portals/boards/A25.svg) · [ADM-21 · User Accounts](figma/portals/boards/A26.svg) · [ADM-22 · Roles & Permissions](figma/portals/boards/A27.svg) · [ADM-23 · Activity Logs](figma/portals/boards/A28.svg)
- [ ] نفّذ طلبات الدعم والإعدادات مع مراجعة التغييرات.

  [ADM-24 · Support Requests](figma/portals/boards/A29.svg) · [ADM-25 · Settings](figma/portals/boards/A30.svg)

### المعلّم

- [ ] من الجدول افتح فصل 5A وسجّل 26 حاضرًا وطالبًا متأخرًا وآخر غائبًا. راجع الإجمالي قبل التأكيد.

  [TCH-01 · Dashboard](figma/portals/boards/T01.svg) · [TCH-02 · My Classes](figma/portals/boards/T02.svg) · [TCH-03 · My Students](figma/portals/boards/T03.svg) · [TCH-09 · Timetable](figma/portals/boards/T04.svg) · [TCH-04 · Attendance](figma/portals/boards/T05.svg)
- [ ] احفظ المسودة، انشر الواجب، صحّح التسليم وأعد التعليق منفصلًا عن نشر الدرجة.

  [TCH-05 · Assignments](figma/portals/boards/T07.svg) · [TCH-06 · Exams](figma/portals/boards/T11.svg) · [TCH-07 · Grades](figma/portals/boards/T12.svg)
- [ ] اربط المواد بالحصص ومواعيد الجلسات.

  [TCH-08 · Learning Materials](figma/portals/boards/T13.svg) · [TCH-10 · Online Meetings](figma/portals/boards/T14.svg) · [TCH-11 · School Calendar](figma/portals/boards/T16.svg)
- [ ] راجع الإعلان والإشعارات المقروءة والفارغة والدعم والملف الشخصي.

  [TCH-12 · Announcements](figma/portals/boards/T17.svg) · [TCH-13 · Notifications](figma/portals/boards/T18.svg) · [TCH-14 · Help & Support](figma/portals/boards/T20.svg) · [TCH-15 · Profile](figma/portals/boards/T19.svg)

### الطالب والمساعد

- [ ] افتح الحصة من الجدول وارجع للمقرر نفسه.

  [STU-01 · Dashboard](figma/portals/boards/S01.svg) · [STU-02 · My Courses](figma/portals/boards/S02.svg) · [STU-03 · Timetable](figma/portals/boards/S04.svg) · [STU-04 · Online Meetings](figma/portals/boards/S05.svg)
- [ ] اقطع الرفع وأعد المحاولة، وتأكد من صدور إيصال واحد وبقاء الدرجات غير المنشورة مخفية.

  [STU-05 · Assignments](figma/portals/boards/S07.svg) · [STU-06 · Exams & Quizzes](figma/portals/boards/S11.svg) · [STU-07 · Grades](figma/portals/boards/S12.svg) · [STU-08 · Attendance](figma/portals/boards/S13.svg)
- [ ] افتح ملف الدرس، راجع صفحة الاستشهاد، اختبر سؤالًا بلا دليل ثم تدريبًا بإجابة خاطئة وإعادة محاولة. لا تغيّر النتيجة الرسمية.

  [STU-09 · Learning Materials](figma/portals/boards/S14.svg) · [STU-10 · AI Study Assistant](figma/portals/boards/X01.svg)
- [ ] اختبر الانتقال من الإشعار إلى السياق الصحيح ثم العودة.

  [STU-11 · Announcements](figma/portals/boards/S17.svg) · [STU-12 · Notifications](figma/portals/boards/S18.svg) · [STU-13 · School Calendar](figma/portals/boards/S16.svg) · [STU-14 · Help & Support](figma/portals/boards/S20.svg) · [STU-15 · Profile](figma/portals/boards/S19.svg)

### ولي الأمر

- [ ] بدّل بين نور وآدم. تأكد أن إيصال نور لا يظهر لآدم وأن الدفع المعلق لا يُعاد.

  [PAR-01 · Dashboard](figma/portals/boards/P01.svg) · [PAR-02 · My Children](figma/portals/boards/P03.svg) · [PAR-03 · Fees & Payments](figma/portals/boards/P04.svg)
- [ ] تحقق من هوية الابن في كل سجل أكاديمي.

  [PAR-04 · Attendance](figma/portals/boards/P10.svg) · [PAR-05 · Grades](figma/portals/boards/P11.svg) · [PAR-06 · Assignments](figma/portals/boards/P12.svg) · [PAR-07 · Exams](figma/portals/boards/P13.svg)
- [ ] طابق الجداول والاجتماعات والتقويم مع الابن المختار.

  [PAR-08 · Timetable](figma/portals/boards/P14.svg) · [PAR-09 · Online Meetings](figma/portals/boards/P15.svg) · [PAR-12 · School Calendar](figma/portals/boards/P16.svg)
- [ ] افتح تنبيه الرسوم الخاص بآدم وتحقق من سياق الحساب قبل عرض التفاصيل.

  [PAR-10 · Announcements](figma/portals/boards/P17.svg) · [PAR-11 · Notifications](figma/portals/boards/P18.svg) · [PAR-13 · Help & Support](figma/portals/boards/P20.svg) · [PAR-14 · Profile](figma/portals/boards/P19.svg)

## W5 | الاختبار وربط الخدمات والتسليم

- [ ] سجّل رقم الوجهة واللغة والمقاس والحالة في طلب الدمج. اختبر كل وجهة بالعربي والإنجليزي على عرض ضيق وواسع، وراجع نقاط 360 و390 و768 و1280 و1440 و1920. عند غياب مثال موبايل، راجع صورة التكييف مع الفريق قبل إغلاق المهمة.
- [ ] شغّل البناء والتحليل والاختبارات المضافة. اختبر الرجوع والتحديث والنصوص الطويلة والتركيز ولوحة المفاتيح وقارئ الشاشة. راجع [سجل الجودة](handoff/qa/README.md). قياسات التصميم وحدها لا تختبر التطبيق.
- [ ] في [المرحلة 24](ROADMAP.md) اتفق مع Flutter والـ Backend على حقول الجلسة والأدوار والأخطاء والصفحات والملفات وحالات النتائج. استبدل مصدر البيانات الوهمية تدريجيًا في بيئة اختبار. تحقق من الصلاحيات على الخادم وأعد فحص انقطاع الاتصال ومنع التكرار.
- [ ] في المرحلة 25 أرفق خطوات التشغيل من نسخة جديدة، ونتائج الاختبارات والمشكلات المتبقية. استخدم بيانات وهمية فقط، وراجع [قيود الأصول](handoff/ASSET_MANIFEST.csv) قبل أي نشر عام.
