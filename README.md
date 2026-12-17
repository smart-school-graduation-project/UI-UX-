<img src="docs/branding/graduation-cap/EduSmart-Academy.svg" width="250" alt="EduSmart Academy">

# EduSmart Academy · Web & Flutter

## ابدأ من هنا

اختار خطة فريقك. كل ملف فيه أوامر التأسيس، أول طلب دمج، المهام بالترتيب، روابط التصميم واختبارات القبول. المستودع الحالي فيه ملفات التصميم والتوثيق فقط.

| الفريق | خطة التنفيذ | أول تسليم |
| --- | --- | --- |
| React + TypeScript | [خطة الفرونت إند للويب](docs/FRONTEND_ROADMAP.md) | [الرئيسية](docs/figma/public/01-Home.svg) على `/en` و`/ar` مع قائمة متجاوبة |
| Flutter + Dart | [خطة تطبيق الموبايل](docs/FLUTTER_ROADMAP.md) | [الرئيسية والقائمة](docs/figma/gate6/EduSmart-390.pdf) ص 1 و2 و56 و57، وتبديل اللغة والرجوع |

يقدر الفريقان يشتغلوا بالتوازي. المقترح إن الويب يكون في `web/` والتطبيق في `mobile/`. استخدموا معرّفات [خريطة الشاشات](docs/handoff/TRACEABILITY.md) نفسها في المهام وطلبات الدمج. ابدأوا ببيانات وهمية واتفقوا على حالات النجاح والفشل لكل مسار مشترك.

## Review the design

| To do this | Open |
| --- | --- |
| Review the visual identity | [Brand boards](docs/figma/previews/) · [Brand guidelines](docs/branding/VISUAL_IDENTITY.md) |
| Find a screen by route ID | [Visual index](docs/handoff/TRACEABILITY.md) · [Route paths and PDF pages](docs/handoff/ROUTES.csv) |
| Compare the approved desktop screens | [Public site and sign-in](docs/figma/public/EduSmart-Review.pdf) · [Portals and assistant](docs/figma/portals/EduSmart-Gate-5.pdf) |
| Inspect Arabic and responsive examples | [Six widths](docs/figma/gate6/README.md) · [Interaction map](docs/figma/gate6/Interaction-map.csv) |
| Inspect the original design files | [Figma index](docs/figma/FIGMA_LINKS.md) · [Component library](docs/design-system/EduSmart-Library.fig) · [Portal file](docs/figma/portals/EduSmart-Portals.fig) |
| Use approved assets | [Logo](docs/branding/LOGO_GUIDELINES.md) · [Images](docs/figma/homepage/assets/) · [Asset inventory](docs/handoff/ASSET_MANIFEST.csv) |

Open large files from a local checkout. Each desktop SVG is a full screen reference. Build the interface with semantic components and use individual assets from the [manifest](docs/handoff/ASSET_MANIFEST.csv). The [responsive SVG archive](docs/figma/gate6/Screen-sources.zip) is organized by width and language. For example, open `360/AR-home.svg` for the Arabic home page.

## Scope by platform

The approved web stack is **React, TypeScript and Vite** with a client router. Package versions, optional libraries, hosting and backend technology are open decisions. See the [architecture](docs/handoff/FRONTEND_ARCHITECTURE.md).

The [web roadmap](docs/FRONTEND_ROADMAP.md) covers 19 public and 69 workspace destinations. The [Flutter roadmap](docs/FLUTTER_ROADMAP.md) starts with 23 destinations that have phone references. It lists the remaining 65 separately for mobile scope and layout review.

### Review each change

- Identify the route ID, role and state. Compare both languages at desktop and narrow widths. The 142 desktop boards cover all 88 destinations. For the 65 without bilingual examples, apply the [responsive](docs/design-system/RESPONSIVE_GUIDELINES.md) and [RTL](docs/design-system/RTL_GUIDELINES.md) guidelines.
- Test keyboard navigation, focus, validation and recovery where applicable. Use the [approved control border correction](docs/handoff/qa/ISSUE_REGISTER.md) `#827A96` even where an older export shows a lighter stroke.
- Keep personal records, credentials and live payments out of the demo. Confirm usage rights before public distribution of the logo or concept photography.

[Documentation index](docs/README.md) · [QA evidence](docs/handoff/qa/README.md) · [Design decisions](docs/DESIGN_DECISIONS.md)
