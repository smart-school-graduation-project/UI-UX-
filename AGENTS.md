# EduSmart implementation guide

The owner approved the web design and Gate 7. The repository began as a design handoff. Start development when the user assigns implementation. A request to review or update the plans stays within documentation.

## Select the assigned track

| Assignment | Read first | Application directory | First deliverable |
| --- | --- | --- | --- |
| Web, React or frontend | [Web roadmap](docs/FRONTEND_ROADMAP.md) | `web/` | W0–W1, bilingual home page and responsive menu |
| Flutter or mobile app | [Flutter roadmap](docs/FLUTTER_ROADMAP.md) | `mobile/` | M0–M1, bilingual home screen, menu and Back behavior |

Use the roadmap named in the request. If an implementation request leaves the platform ambiguous and either track could apply, clarify which team the work is for. Work within the assigned track. Both teams can proceed independently with fictional data.

## Resume from the checkout

1. Read the selected roadmap's **Current checkpoint** and **Execution order**. Check `git status --short --branch`, recent commits, existing app files, lockfiles and local instructions. Preserve other contributors' edits. Never scaffold over an existing app.
2. Reconcile the checkpoint with the code and tests. If they disagree, verify the most recent claimed result and correct the checkpoint. Resume a partial task before starting the next eligible one. Follow the user's requested scope and task IDs.
3. Look up each route in [ROUTES.csv](docs/handoff/ROUTES.csv) and [the screen index](docs/handoff/TRACEABILITY.md). Inspect the actual SVG, PDF pages and individual [assets](docs/handoff/ASSET_MANIFEST.csv). Use the [handoff](docs/handoff/DEVELOPER_HANDOFF.md) for full fields and behavior, [tokens](docs/design-system/Tokens.json) for styles and [D01](docs/handoff/qa/ISSUE_REGISTER.md) for control outlines. Preserve the original designs. Build real controls with the supplied assets. The standalone viewer is intentionally excluded.
4. Implement tasks in dependency order. Run the relevant checks as you work. Record any blocked check, its reason and how to rerun it. Continue independent work within scope. Keep demo data fictional and production services disconnected.
5. Update the selected roadmap in the same change. Check completed tasks only after verification. Replace the checkpoint with the latest result, partial work, evidence, blockers and exact next task. Include affected route IDs, file paths and commands. A teammate should be able to resume without chat history.

Use the team roadmaps for current task status. [Design progress](docs/DESIGN_PROGRESS.md) records the original handoff. Update the [master roadmap](docs/ROADMAP.md) when a web phase starts or passes its acceptance checks. Keep Flutter progress separate from web approvals. Keep documentation in English and application content in both English and Arabic.
