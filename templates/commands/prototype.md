---
description: Generate lightweight HTML prototypes for each screen to validate flows and layouts before implementation (Headless UI + Tailwind defaults)
---

## User Input

```text
$ARGUMENTS
```

You MUST consider the user input before proceeding (if not empty).

## Outline

1. Load feature context (paths only):
   - FEATURE_DIR, SPEC, PLAN (from existing files in the active feature directory)
   - If missing, instruct user to run `/speckit.specify` and `/speckit.plan` first

2. Extract screens and flows:
   - From SPEC: list flows → screens (use UI/UX Specification section)
   - From PLAN: verify layout system and component mapping exist

3. For each screen, generate `prototypes/[screen].html` using `/templates/prototype-template.html`:
   - Inject placeholders: [[FLOW]], [[SCREEN]], [[BRAND]], [[PRIMARY]], [[SIDEBAR]], [[FOOTER]]
   - Keep structure semantic; use Tailwind CDN; annotate with data-region/data-component/data-interactions

4. Produce `prototypes/README.md` summarizing:
   - Screen list, primary actions, main regions, links to the generated HTML files

5. Stop and report paths created. Do NOT implement application logic here.

## Notes

- This command focuses on validating UX flows and layouts. Visual style relies on Tailwind defaults.
- Interactions may be annotated; actual behavior is verified later during implementation.

