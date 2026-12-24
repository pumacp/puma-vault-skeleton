---
id: CSS-Snippets-Guide
title: "CSS Snippets & Obsidian Styling Guide"
type: meta
jd: "00.06"
para: Meta
tags: [meta, css, snippets, obsidian, styling]
created: 2026-03-01
---

# 🎨 CSS Snippets & Obsidian Styling Guide

> [!info] Optional
> The skeleton ships **no stylesheet** and looks fine without one. This note shows how to add your own.

## Add a snippet
1. In Obsidian, open *Settings → Appearance → CSS snippets* and select the folder icon. Obsidian opens `.obsidian/snippets`.
2. Create a file there, for example `my-callouts.css`, and paste the CSS below.
3. Return to *CSS snippets*, reload the list, and turn the snippet on.

## Example: custom callouts
```css
.callout[data-callout="fleeting"] {
  --callout-color: 234, 179, 8;
  --callout-icon: lucide-zap;
}
.callout[data-callout="literature"] {
  --callout-color: 59, 130, 246;
  --callout-icon: lucide-book-open;
}
.callout[data-callout="permanent"] {
  --callout-color: 34, 197, 94;
  --callout-icon: lucide-gem;
}
```

Use them in any note:

```markdown
> [!fleeting] Fleeting note
> Raw capture, to process within 48 hours.

> [!literature] Literature note
> An insight from an external source.

> [!permanent] Permanent note
> A stable, atomic idea.
```

Without the snippet, Obsidian shows these callouts in its default style.

## Maturity tags
```markdown
#seedling  → new idea, needs more evidence
#growing   → several sources support it
#evergreen → stable and reused across contexts
```

## Graph view colours
In the graph view settings, add a group for each area:

| Query | Suggested colour |
|-------|------------------|
| `path:"20 - Literature"` | Blue |
| `path:"30 - Permanent"` | Green |
| `path:"40 - Projects"` | Orange |
| `path:"60 - Resources"` | Yellow |
| `path:"80 - MOC"` | Purple |
| `path:"90 - GTD"` | Red |

To hide the system and archive areas, filter with `-path:"00 - Meta" -path:"70 - Archive"`.

## See also
[[MOC Snippets]] · [[Recommended-Plugins]] · [[MOC Meta]]
