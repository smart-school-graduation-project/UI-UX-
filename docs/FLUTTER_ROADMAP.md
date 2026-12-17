# EduSmart Academy | خطة تنفيذ Flutter

**أول طلب دمج** يفتح الشاشة الرئيسية على هاتف، يعرض القائمة، يغيّر اللغة ويحافظ على الشاشة الحالية. ابدأ من [تصميم 390](figma/gate6/EduSmart-390.pdf) ص 1 و2 بالعربي وص 56 و57 بالإنجليزي. قارِن النتيجة بـ[تصميم 360](figma/gate6/EduSmart-360.pdf).

هذه خطة مقترحة لتطبيق Flutter استنادًا إلى تصميمات الويب المتجاوبة. التصميمات الحالية تغطي **23 وجهة و55 حالة لكل لغة** بأمثلة موبايل. استخدمها لتنفيذ أول نسخة ببيانات وهمية. باقي الوجهات لها مرجع كمبيوتر فقط. تفاصيل سلوك التطبيق الأصلي ونطاق الإصدار الأول مفتوحة لاتفاق الفريق.

[مرجع التابلت 768](figma/gate6/EduSmart-768.pdf) · [ملفات Figma حسب المقاس](figma/gate6/README.md) · [أرشيف SVG](figma/gate6/Screen-sources.zip) · [خريطة التفاعلات](figma/gate6/Interaction-map.csv) · [خطة الويب](FRONTEND_ROADMAP.md)

## M0 | تجهيز بيئة التطوير

نقترح مجلد `mobile/` للتطبيق، بجانب مجلد `web/` للويب. كلا الفريقين يقدر يبدأ من ملفات التصميم بدون انتظار كود الفريق الآخر. جهّز Flutter SDK ومحاكيًا أو جهازًا فعليًا، وراجع [مرجع أوامر Flutter](https://docs.flutter.dev/reference/flutter-cli).

**أول مطوّر فقط** ينفّذ التأسيس من جذر نسخة Git إذا لم يكن `mobile/` موجودًا. الأوامر تفترض استهداف Android وiOS.

```sh
git switch -c mobile/pub-01-home
flutter doctor
flutter devices
flutter create --platforms=android,ios --project-name edusmart_mobile mobile
cd mobile
flutter pub get
flutter run
```

بعد دمج التأسيس ابدأ من `cd mobile` ثم `flutter pub get` و`flutter run`. ضمّن `pubspec.lock` للتطبيق وسجّل إصدار Flutter وDart وطريقة اختيار الجهاز في `mobile/README.md`. اختبر Android على جهاز الفريق المتاح، وخصّص جهاز macOS مع Xcode لاختبار iOS. لا ترفع مفاتيح التوقيع أو شهادات التوزيع.

- [ ] اقترحوا تقسيم `lib/app/` للتوجيه واللغة، و`lib/ui/` للسمة والمكونات، و`lib/features/` للوظائف، و`lib/data/` للبيانات الوهمية ومصادرها. اتفقوا على طريقة إدارة الحالة قبل توزيع الوحدات. احتفظوا بحالة الطلب أو الواجب خارج عمر الشاشة التي تعرضها.
- [ ] حوّلوا [قيم التصميم](design-system/Tokens.json) إلى `ThemeData` وأنماط مشتركة. طابقوا الخلفية `#F5F3FF` والنص `#170D30` والإجراء الرئيسي `#7041E6` وحدود الحقول المصححة `#827A96`. راجعوا [المكونات](design-system/COMPONENT_LIBRARY.md) للحالات العادية والتحميل والتعطيل والخطأ.
- [ ] جهّزوا ملفات ترجمة ARB للعربي والإنجليزي، وسجّلوا الأصول المستخدمة فقط في `pubspec.yaml`. استخدموا [الشعار](branding/graduation-cap/EduSmart-Academy.svg) و[الصور الأصلية](figma/homepage/assets/) مع دعم عرض SVG. ملفات [الخطوط](branding/TYPOGRAPHY.md) تحتاج توفير النسخ المرخّصة وإرفاق إشعاراتها. استخدموا Alexandria للعربية وFraunces للعناوين الإنجليزية وPlus Jakarta Sans لباقي الواجهة الإنجليزية.
- [ ] ابنوا Widgets قابلة للتمرير والقراءة والتفاعل. احتفظوا بلوحات SVG وPDF الكاملة داخل التوثيق للمقارنة، وحمّلوا التطبيق بالأصول الفردية فقط.

## M1 | أول شاشة واختبار قابل للتكرار

1. فكّوا [أرشيف الشاشات](figma/gate6/Screen-sources.zip) خارج مجلد التطبيق. افتحوا `390/AR-home.svg` و`390/AR-menu.svg` ونظيريهما `390/EN-home.svg` و`390/EN-menu.svg`. اختاروا نفس المسارات داخل `360/` و`768/` عند اختبار المقاسات الأخرى.
2. نفّذوا الرأس والشعار وزر اللغة والقائمة ومحتوى الرئيسية وبطاقاتها. ابدأوا بهامش 20 وفاصل 16 وأربعة أعمدة في الهاتف. انتقلوا إلى 8 أعمدة وهامش 32 في التابلت. اعتبروا القيم وحدات منطقية كنقطة بداية، واضبطوا التخطيط حسب المساحة المتاحة باستخدام `SafeArea` و`LayoutBuilder`.
3. فلتروا [Interaction-map.csv](figma/gate6/Interaction-map.csv) على `Width=390` و`Frame=AR-home`. طبّقوا الانتقالات بحسب `Target`. صمّموا مناطق اللمس من حجم الزر الفعلي. الإحداثيات في الملف تخص لوحة التصميم.
4. اختبروا التسلسل `AR-home → AR-menu → EN-menu → EN-home` بزر الرجوع، ثم أعيدوا فتح القائمة. افحصوا اتجاه القراءة وحالة القائمة بعد تغيير اللغة. أرفقوا صورًا عند 360 و390، واختبار Widget يثبت الرجوع للرئيسية، وسجّلوا الروابط المؤجلة إلى M2.

## دليل الشاشات

الأرقام تخص صفحات [PDF الهاتف](figma/gate6/EduSmart-390.pdf) ونفسها في [360](figma/gate6/EduSmart-360.pdf) و[768](figma/gate6/EduSmart-768.pdf). اضغط على رقم الوجهة لفتح مرجع المحتوى الكامل. طابق اسم الحالة مع بادئة اللغة في الأرشيف. مثلًا حالة `guardian` في صف التقديم تقابل ص 10 بالعربي وص 65 بالإنجليزي.

| الخطوة | الوجهة ومرجع المحتوى | أسماء الحالات بالترتيب | صفحات AR | صفحات EN |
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

## M2 | الاستكشاف والتقديم

- [ ] انتقل من الرئيسية إلى البرامج. من الفعاليات افتح معرض العلوم ثم نموذج التواصل، اعرض تأكيد الإرسال وارجع للرئيسية. جرّب الرجوع مع لوحة المفاتيح مفتوحة.
- [ ] نفّذ المسار `apply → student → guardian → grade → documents`. استخدم [حقول الطلب الكامل](handoff/DEVELOPER_HANDOFF.md#admission-fields) وشاشة بعمود واحد. حافظ على المسودة وتحقّق من حقول التحويل عند تغيير نوع الالتحاق.
- [ ] جرّب غياب شهادة التحويل ثم `invalid → ready → review → thanks`. اعرض المرجع مرة واحدة. افحص المتابعة من `track` بالبريد والمرجع دون جلسة دخول. اختبر بقاء البيانات عند تغيير اللغة وظهور الخطأ فوق لوحة المفاتيح.

## M3 | الدخول والتنقل

- [ ] اربط كل دور بوجهته. اختبر `learnerLogin → denied → learner` بحساب وهمي بعد إعادة المحاولة. احتفظ بالمعرّف وامسح كلمة المرور. نفّذ `reset → email → login` لاستعادة الوصول.
- [ ] افتح قائمة الدور من لوحته ثم استخدم الرجوع. عند تسجيل الخروج امسح سجل التنقل والسياق الخاص بالدور. تأكد أن الرجوع لا يعيد كشف شاشة حساب سابق.
- [ ] ابنِ بطاقات للسجلات تعرض الاسم والمعرّف والحالة والإجراء. اعرض التحميل والفراغ والخطأ وإعادة المحاولة. بعدها يمكن توزيع مسارات M4 بالتوازي.

## M4 | مسارات البوابات

- [ ] **الإدارة** — من `admin` قارن السجلين ثم راجع ولي الأمر والسعة وأكّد التسكين. تحقّق أن `roster` يعرض الطالب مرة واحدة. راجع [تفاصيل القبول](figma/portals/boards/A03.svg).
- [ ] **المعلّم** — من `teacher` افتح `register` واعرض ملخص `recorded`. افصل الغياب عن التأخير. من `task` انشر الواجب وتحقق أن المسودة لا تظهر للطالب قبل النشر.
- [ ] **الطالب** — جرّب `submit → offline → submitted` مع استعادة المحاولة نفسها بعد فشل الرفع وإظهار إيصال واحد. ارجع للمقرر دون فقد الملف المحدد.
- [ ] **مساعد الدراسة** — من `chat` افتح `source` وارجع. اختبر `unsupported` عند غياب الدليل. جرّب `quiz → quizWrong → quiz → quizGood` وراجع ثبات الدرجات الرسمية.
- [ ] **ولي الأمر** — من `parentNav` بدّل بين نور وآدم. راجع دفعة نور المعلّقة وإيصالها، ثم فشل دفعة آدم، ومراجعة الإعادة والإلغاء. تأكد من بقاء معرّف الطفل الصحيح وعدم تنفيذ أي دفع حقيقي.

## M5 | توسيع نطاق الموبايل

باقي **65 وجهة** موجودة في [فهرس التصميمات](handoff/TRACEABILITY.md). فلتر [ROUTES.csv](handoff/ROUTES.csv) على `Coverage = Desktop only`. الأعداد التالية قائمة مرشحة للتخطيط. حدّدوا الأولويات مع صاحب المشروع قبل اعتبارها ضمن الإصدار الأول.

- [الموقع العام والدخول](handoff/TRACEABILITY.md#public) (8) — `PUB-02`، `PUB-04`، `PUB-05`، `PUB-06`، `PUB-14`، `PUB-16`، `PUB-18`، `PUB-19`.
- [الإدارة](handoff/TRACEABILITY.md#admin) (22) — `ADM-03`، `ADM-04`، `ADM-05`، `ADM-07`، `ADM-08`، `ADM-09`، `ADM-10`، `ADM-11`، `ADM-12`، `ADM-13`، `ADM-14`، `ADM-15`، `ADM-16`، `ADM-17`، `ADM-18`، `ADM-19`، `ADM-20`، `ADM-21`، `ADM-22`، `ADM-23`، `ADM-24`، `ADM-25`.
- [المعلم](handoff/TRACEABILITY.md#teacher) (12) — `TCH-02`، `TCH-03`، `TCH-06`، `TCH-07`، `TCH-08`، `TCH-09`، `TCH-10`، `TCH-11`، `TCH-12`، `TCH-13`، `TCH-14`، `TCH-15`.
- [الطالب](handoff/TRACEABILITY.md#student) (12) — `STU-02`، `STU-03`، `STU-04`، `STU-06`، `STU-07`، `STU-08`، `STU-09`، `STU-11`، `STU-12`، `STU-13`، `STU-14`، `STU-15`.
- [ولي الأمر](handoff/TRACEABILITY.md#parent) (11) — `PAR-04`، `PAR-05`، `PAR-06`، `PAR-07`، `PAR-08`، `PAR-09`، `PAR-10`، `PAR-11`، `PAR-12`، `PAR-13`، `PAR-14`.

لكل وجهة مختارة، افتحوا اللوحات الكاملة واستخرجوا الحقول والإجراءات. حوّلوا الجدول إلى بطاقات وراجعوا التمرير والقائمة ومسار الرجوع. أرفقوا مقترح 360 بالعربي و390 بالإنجليزي، وسجّلوا أي قرار يخص التطبيق وحده. مثال مناسب للبداية هو [إكمال تعيين كلمة المرور](figma/public/14a-Reset.svg) بعد رسالة الاستعادة، مع [انتهاء صلاحية الرابط](figma/public/14c-Expired.svg).

## M6 | الاختبارات والتسليم

- [ ] راجعوا [اتجاه النصوص](design-system/RTL_GUIDELINES.md) عند 360 و390 و768 مع تكبير الخط. استخدموا `EdgeInsetsDirectional` و`AlignmentDirectional` واعزلوا البريد و`ADM-2026-015` والمعادلات باتجاه LTR. اتركوا اتجاه الصور والشعار ثابتًا. افحصوا تسميات قارئ الشاشة ومناطق لمس 48 × 48 وحدة منطقية كهدف مقترح للهاتف.
- [ ] اختبروا الرجوع وتبديل اللغة والخروج والعودة للتطبيق أثناء ملء النموذج وانقطاع الشبكة أثناء الإرسال. راجعوا أي عناصر مخفية أسفل لوحة المفاتيح. ميّزوا بين اختبار المحاكي والجهاز الفعلي.
- [ ] شغّلوا `flutter analyze` و`flutter test` من مجلد التطبيق، وأضيفوا اختبارات تنقل للمسارات السابقة. أرفقوا مع كل طلب دمج رقم الوجهة والحالة والجهاز والمقاس واللغة وصورة المقارنة ونتائج الاختبار.
- [ ] اتفقوا مع فريق الويب والـ Backend على معرّفات السجلات والصلاحيات وصيغ الأخطاء والرفع وحالات الانتظار. ابدأوا ببيانات وهمية واستبدلوها بخدمات بيئة الاختبار عند توافرها. لا تستخدموا بيانات شخصية حقيقية أو مفاتيح إنتاج.
- [ ] سلّموا تعليمات تشغيل من نسخة جديدة، ونسخة تجريبية للمنصات المختبرة، وقائمة بالمشكلات والوجهات المؤجلة. راجعوا [قيود الصور والشعار](handoff/ASSET_MANIFEST.csv) قبل التوزيع العام.
