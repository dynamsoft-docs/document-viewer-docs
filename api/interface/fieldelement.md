---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface FieldElement
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface FieldElement
breadcrumbText: Interface FieldElement
description: Dynamsoft Document Viewer Documentation API Reference Interface FieldElement Page
permalink: /api/interface/fieldelement.html
---

# FieldElement

The rendered DOM elements of a form widget. It is returned by [`EditViewer.getFieldElements()`]({{ site.api }}class/editviewer.html#getfieldelements).

## Syntax

```typescript
interface FieldElement {
  container: HTMLElement;
  content: HTMLElement;
}
```

## Attributes

### container

The outer `<section>` element of a single widget. It wraps the control and carries the layout and style of the widget on the page.

### content

The actual interactive form element, such as `<input>`, `<select>` or `<textarea>`, depending on the widget type. For example, you can read the value of a text field from it or call its `focus()` method.

## Remark

- Both elements are managed by the viewer. You can read or focus the `content` element, but do not replace or remove the `container` or `content` element.
- A field can have multiple widgets; for example, radio buttons are separate widgets. Use [`EditViewer.getFieldElements()`]({{ site.api }}class/editviewer.html#getfieldelements) to get all the elements of a field that are rendered in the current viewer.

## Related

- [`EditViewer.getFieldElements()`]({{ site.api }}class/editviewer.html#getfieldelements)
- [`IFormWidgetClickedEvent`]({{ site.api }}interface/iformwidgetclickedevent.html)
- [`FormWidget`]({{ site.api }}interface/formwidget.html)
