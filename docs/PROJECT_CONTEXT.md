# Project context — game-breakout-mobile

Breakout brick-breaking game; verify paddle input, collisions, brick/HUD readability and feedback.

Godot 4.7.2, GDScript, mobile portrait; source in scripts/ and scenes/, tests in tests/. Read README and project.godot for current contracts. Existing CI runs rules, navigation/UI and smoke tests; do not claim device QA or release readiness from CI alone. Canonical [individual roadmap](https://github.com/pitinga/pitinga-development/blob/main/docs/MOBILE-GAMES-ROADMAP.md); use the matching MGS task and keep private planning private.

Workflow: Godot regression tests, safe merged-branch cleanup, Capture game screenshots, AI Project Review (private dispatch). Screenshots: docs/screenshots/; generated from real running game and accompanied by source SHA. Review results live in private game-mobile-builds; dispatch requires PRIVATE_REVIEW_DISPATCH_TOKEN or start the private workflow directly. No publication or commercial change authorized by this context.

## Handoff — first Copilot review (2026-12-07 UTC)

First static and visual review completed; [private report](https://github.com/pitinga/game-mobile-builds/blob/main/docs/ai-reviews/game-breakout-mobile/latest.md). Findings are candidates for validation, not runtime reproduction or release approval. Keep detailed security findings and reports private. P0 remains the latest stable Godot baseline (currently 4.7.2), including engine, export templates and CI.

- P0: reproduce the UP/DOWN arrow-key paddle displacement; preserve horizontal behavior and add input regression tests; establish Android export/device gates.
- P1: stop idle/paused redraws, expose accessible controls and test collision/feedback states.
- P2: refine sparse PRO presentation, review public licensing metadata.

Before implementation: map the work to the existing private MGS backlog, reproduce findings, preserve product contracts, add regression evidence and refresh affected screenshots. Do not activate monetization or publish builds. Follow-up review only after tested changes; physical Android QA remains a separate gate. No issue acceptance is implied.
