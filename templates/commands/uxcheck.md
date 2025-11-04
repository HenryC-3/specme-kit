---
description: Validate UX prototypes with mcp-chrome-devtools for naming, regions, primary actions, and layout conventions
---

## User Input

```text
$ARGUMENTS
```

You MUST consider the user input before proceeding (if not empty).

## Outline

1. Locate prototypes folder in the active feature directory: `prototypes/`
   - If missing, instruct user to run `/speckit.prototype` or ensure `/speckit.tasks` generated the prototype tasks

2. For each `prototypes/*.html`, open in the browser via mcp-chrome-devtools and evaluate:

```js
(() => {
  const regions = document.querySelectorAll('[data-region]').length;
  const components = document.querySelectorAll('[data-component]').length;
  const primaries = document.querySelectorAll('[data-primary="true"]').length;
  const hasGrid = !!document.querySelector('[class*="grid"]');
  const missingInteractions = Array.from(document.querySelectorAll('[data-region]'))
    .filter(n => !n.hasAttribute('data-interactions'))
    .map(n => n.getAttribute('data-region'));
  return { regions, components, primaries, hasGrid, missingInteractions };
})();
```

3. Produce a compact Markdown table summarizing results. Mark FAIL if:
   - `regions < 3`, or `primaries < 1`, or `hasGrid == false`, or `missingInteractions.length > 0`

4. Stop with report. Do NOT modify files here. If FAIL, suggest to refine the prototype before `/speckit.implement`.

## Notes

- This command is non-destructive and intended to gate implementation on UX basics.
- a11y checks are out of scope here and may be handled separately if enabled.

