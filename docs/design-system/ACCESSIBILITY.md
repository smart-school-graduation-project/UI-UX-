# Accessibility baseline

Target [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/). Only the listed static color pairs and typographic specimens were evaluated in this phase. Full conformance depends on later design and runtime testing.

- Aim for 4.5∶1 for normal text and at least 3∶1 for qualifying large text. Require 3∶1 against adjacent surfaces for necessary graphics and control boundaries. Keep text away from busy images. Review the [pair table](../branding/COLOR_PALETTE.md).
- Proposed focus treatment is a visible 2 px contrasting ring with 2 px separation. Preserve logical keyboard order, visible focus and dismissal with return focus. Avoid sticky headers hiding focused content.
- Prefer 44 × 44 px touch areas. Check the 24 × 24 CSS px minimum or applicable spacing exceptions in [SC 2.5.8](https://www.w3.org/TR/WCAG22/#target-size-minimum).
- Keep persistent labels, error summary and field-specific correction. Mark required selects before validation. Announce result changes, provide accessible table headings and text alternatives for charts.
- Test zoom, reflow, language direction, screen readers, accessible authentication, reduced motion and keyboard-only journeys. Track each issue by frame, affected role, severity and retest evidence.
