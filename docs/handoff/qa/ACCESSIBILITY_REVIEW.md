# WCAG 2.2 AA design review

17 December 2026 · Phase 20.1 · Static review only

Use the [W3C WCAG 2.2 recommendation](https://www.w3.org/TR/WCAG22/) as the acceptance reference. Results cover review artwork and authored prototype destinations. A rendered application, its accessibility tree and the live service have yet to be tested. No conformance claim is made.

## Evidence

| Topic | Checked in the design files | Remaining test |
| --- | --- | --- |
| Text contrast, 1.4.3 | [56 set and color combinations](CONTRAST.csv) across 6,111 portal text runs and 11,244 bilingual runs. Lowest estimated ratio was 5.85 on violet. [1,383 public outline samples](PUBLIC_COLOR_SAMPLES.csv) had a minimum of 4.93. | Review actual fonts and all states at 4.5 for normal text and 3 for large text. Check any new image overlay separately. |
| Control visibility, 1.4.11 | Pale borders on white measured 1.51 and 1.44. [Approved corrections](CONTROL_RETEST.csv) measured 4.06 against white and 3.70 against lavender. | Use the stronger boundary where needed to identify the control. Preserve textual numbers for charts and an equivalent data view. Review adjacent colors in the running product. |
| Labels and errors, 1.3.1, 3.3.1–3 | The transfer report has a visible required message. Sign-in failure retains role context. The parent ledger distinguishes a pending payment from a failed one in words. | Associate labels, instructions and corrections with the corresponding inputs. Move focus to an error summary or first invalid field and announce changed status. |
| Keyboard and focus, 2.1.1, 2.1.2, 2.4.3, 2.4.7, 2.4.11 | The component library illustrates focus states. Routing checks found an exit from each state. A visual link does not establish keyboard support. | Navigate the entire admission, upload and quiz paths by keyboard. Check visible focus, dismissible menus, dialog focus containment and restoration. Ensure sticky elements never hide the focused control. |
| Targets, 2.5.8 | All 5,262 authored prototype rectangles were in bounds, pairwise disjoint within each screen and at least 44 px on each axis. This is the project target. | Verify CSS pixel dimensions and spacing against [W3C target-size guidance](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html). Include small status icons and portal rail controls beyond the prototype. |
| Reflow and text size, 1.4.4, 1.4.10, 1.4.12 | Checked 360, 390, 768, 1280, 1440 and 1920 px. Record cards replace tables on phones. | Test a 320 CSS px viewport, 200% text scaling, 400% browser zoom and user spacing overrides. Inspect two-dimensional timetable scrolling separately. |
| Direction and language, 3.1.1–2 | All 660 frames had a same-state locale target. Inspect guardian email, ADM-2026-015 and the study fraction equation in Arabic. | Verify pronunciation, reading order, identifiers and keyboard movement with Arabic and English assistive technologies. |
| Accessible authentication, 3.3.8 | Role selection, retry and reset paths are illustrated. | Permit password managers, paste and a usable path without memory tests. Preserve the identifier on retry and clear the password. |
| Status and data safety, 3.3.4, 4.1.3 | Payment review includes a cancel path. The learner retry preserves work. Quiz feedback uses words as well as color. | Check announcements with a screen reader, verify review before irreversible changes and test resuming after a timeout. |
| Alternatives and motion, 1.1.1, 2.2.2 | Chart values remain visible. All prototype navigation is instant. | Hide decorative sparks and redundant portraits from assistive technology, name meaningful images, add chart summaries and honor reduced motion. |

## Method and limits

The contrast calculation used sRGB relative luminance with a 0.05 offset. For portal and bilingual layouts the audit matched the text center with the last preceding filled rectangle or ellipse whose bounds contain it. The public audit sampled the most frequent neighboring pixel color above and below each named outline, excluding the logo. Curved shapes, photos and overlays require visual review. Point estimates cannot certify every pixel or state. Brand specimens and component boards were checked selectively. [W3C non-text contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) distinguishes necessary visual indicators from decoration.

[Screen checks](SCREEN_CHECKS.csv) give the size, target count, reachability, source path and SVG digest of each variant. [The action map](../../figma/gate6/Interaction-map.csv) covers PDF navigation. These are design coordinates. Browser semantics, device support and actual service responses remain runtime tests.

## Runtime test record to collect

For each failure record the route, locale, role, fixture, browser and assistive technology versions, viewport, zoom, expected result, observed result and screenshot or short recording. Retest on the original setup and one adjacent size. Begin with Windows keyboard and NVDA, then a touch screen with VoiceOver or TalkBack. Include a long Arabic name, invalid date, no results, an expired session and a failed upload.
