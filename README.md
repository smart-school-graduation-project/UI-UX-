<img src="docs/branding/graduation-cap/EduSmart-Academy.svg" width="250" alt="EduSmart Academy">

# EduSmart Academy · Web & Flutter

## Start here

Choose your team's roadmap for setup commands, the first pull request, task order, design references and acceptance tests. This repository currently contains design files and documentation only.

| Team | Implementation roadmap | First deliverable |
| --- | --- | --- |
| React + TypeScript | [Web frontend roadmap](docs/FRONTEND_ROADMAP.md) | [Home page](docs/figma/public/01-Home.svg) at `/en` and `/ar` with a responsive menu |
| Flutter + Dart | [Mobile app roadmap](docs/FLUTTER_ROADMAP.md) | [Home screen and menu](docs/figma/gate6/EduSmart-390.pdf) on pages 1–2 and 56–57, with language switching and back navigation |

Both teams can work in parallel. We recommend `web/` for the website and `mobile/` for the app. Use the same [route IDs](docs/handoff/TRACEABILITY.md) in issues and pull requests. Start with fictional data and agree on success and failure scenarios for each shared workflow.

## Assign work to a coding agent

Give the agent access to this checkout, including the design files. Each roadmap opens with a checkpoint and an ordered task list. [AGENTS.md](AGENTS.md) explains how to verify progress and leave a handoff. Choose one prompt for the first implementation assignment.

**Web**

> Read AGENTS.md and docs/FRONTEND_ROADMAP.md. Verify the checkpoint against the checkout. Implement the remaining W0 and W1 tasks in order. Test the bilingual home page and menu, update the checkpoint with evidence and the next task, then report the result.

**Flutter**

> Read AGENTS.md and docs/FLUTTER_ROADMAP.md. Verify the checkpoint against the checkout. Implement the remaining M0 and M1 tasks in order. Test the home screen, language switch and Back behavior, update the checkpoint with evidence and the next task, then report the result.

**Resume either track**

> Continue the assigned team's roadmap from its current checkpoint through the next unfinished milestone. Verify existing work before editing, follow dependencies and leave the next agent an updated checkpoint.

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
