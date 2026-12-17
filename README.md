<img src="docs/branding/graduation-cap/EduSmart-Academy.svg" width="250" alt="EduSmart Academy">

# EduSmart Academy · Frontend handoff

**Start with the approved screen designs, images and component specifications.** This is a design handoff. The React application has not been scaffolded. No installation is needed to inspect the files.

## ابدأ من هنا

ابدأ من [فهرس الشاشات](docs/handoff/TRACEABILITY.md). اختار رقم الصفحة وافتح ملف SVG المرتبط بيها. لو عايز تشوف الصفحات بالترتيب، افتح [تصميم الموقع وتسجيل الدخول](docs/figma/public/EduSmart-Review.pdf) أو [تصميم لوحات التحكم](docs/figma/portals/EduSmart-Gate-5.pdf).

أول مهمة هي [الصفحة الرئيسية PUB-01](docs/figma/public/01-Home.svg). استخدم [صور المشروع](docs/figma/homepage/assets/) و[الشعار المعتمد](docs/branding/graduation-cap/EduSmart-Academy.svg) لبناء المكونات. راجع [التصميم العربي للموبايل](docs/figma/gate6/EduSmart-360.pdf) و[قواعد التنفيذ](docs/handoff/DEVELOPER_HANDOFF.md) قبل تسليم الصفحة.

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

## First implementation milestone

The approved stack is **React, TypeScript and Vite** with a client router. Package versions, optional libraries, hosting and backend technology are open decisions. See the [architecture](docs/handoff/FRONTEND_ARCHITECTURE.md).

1. **Build the shared layout and home page.** Start with [design tokens](docs/design-system/Tokens.json), [typography](docs/branding/TYPOGRAPHY.md) and [components](docs/design-system/COMPONENT_LIBRARY.md). Compare `/en` with the [1440 px home](docs/figma/public/01-Home.svg) and `/ar` with page 1 of the [360 px Arabic example](docs/figma/gate6/EduSmart-360.pdf).
2. **Complete the 19 public destinations.** Include the full admission form, tracking, role selection, password recovery and error states. Use the [handoff](docs/handoff/DEVELOPER_HANDOFF.md) for field rules.
3. **Continue with the 69 workspace destinations.** Cover administration, teacher, student, parent and the study assistant with fictional records. API integration follows in [Phase 24](docs/ROADMAP.md).

### Review each change

- Identify the route ID, role and state. Compare both languages at desktop and narrow widths. The 142 desktop boards cover all 88 destinations. For the 65 without bilingual examples, apply the [responsive](docs/design-system/RESPONSIVE_GUIDELINES.md) and [RTL](docs/design-system/RTL_GUIDELINES.md) guidelines.
- Test keyboard navigation, focus, validation and recovery where applicable. Use the [approved control border correction](docs/handoff/qa/ISSUE_REGISTER.md) `#827A96` even where an older export shows a lighter stroke.
- Keep personal records, credentials and live payments out of the demo. Confirm usage rights before public distribution of the logo or concept photography.

[Documentation index](docs/README.md) · [QA evidence](docs/handoff/qa/README.md) · [Design decisions](docs/DESIGN_DECISIONS.md)
