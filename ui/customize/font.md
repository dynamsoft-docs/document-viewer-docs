---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer User Interface - Customize Fonts
keywords: Documentation, Dynamsoft Document Viewer, User Interface, Customize Fonts, CSS Variables
breadcrumbText: Customize Fonts
description: Dynamsoft Document Viewer Documentation User Interface How to Customize Fonts
permalink: /ui/customize/font.html
---

# Customize Fonts

Starting from version 5.1.0, DDV no longer bundles or loads dedicated font files for the UI. Ordinary UI text and title text use the `sans-serif` system font family by default. You can optionally customize the UI fonts with CSS variables.

## CSS font configuration

Configure the following CSS variables on `.ddv-root`:

| CSS Variable | Description |
| --- | --- |
| `--ddv-font-family` | The font stack for regular UI text, such as toolbar labels, menu items, panel text and dialog text. |
| `--ddv-title-font-family` | The font stack for title text. |

```css
.ddv-root {
    --ddv-font-family: "Example Sans", sans-serif;
    --ddv-title-font-family: "Example Display", sans-serif;
}
```

## Remarks

- If a variable is not configured, `sans-serif` is used.
- Provide a font stack instead of a single font, and include a generic family such as `sans-serif` as the fallback. If a custom font is unavailable, the browser falls back to the next font in the stack.
- Because `sans-serif` maps to the system default font, the actual font and glyph metrics may vary across platforms and browsers.
- The variables take effect for the viewer under the configured `.ddv-root`. When the viewer is mounted in a Shadow DOM, define the variables in the stylesheet inside the same Shadow Root.
- Icon fonts (such as `ddvIconFont`) and the fonts used by annotation and stamp content are not affected by these variables.
- The page number font is not controlled by these variables. Configure it with `pageNumberStyle.fontFamily`, whose default value is `sans-serif`.
