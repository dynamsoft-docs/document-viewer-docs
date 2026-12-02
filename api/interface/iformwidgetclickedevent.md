---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface IFormWidgetClickedEvent
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface IFormWidgetClickedEvent
breadcrumbText: Interface IFormWidgetClickedEvent
description: Dynamsoft Document Viewer Documentation API Reference Interface IFormWidgetClickedEvent Page
permalink: /api/interface/iformwidgetclickedevent.html
---

# IFormWidgetClickedEvent

The event object of the `formWidgetClicked` event of [`EditViewer`]({{ site.api }}class/editviewer.html#formwidgetclicked). The event is available when the form [plugin](/features/plugins-and-on-demand-loading.md) is installed.

## Syntax

```typescript
interface IFormWidgetClickedEvent {
  fieldUid: string;
  widgetUid: string;
  el: HTMLElement;
  style: WidgetStyle;
}
```

## Attributes

### fieldUid

The globally unique uid of the field the clicked widget belongs to.

### widgetUid

The uid of the clicked widget.

### el

The DOM element that is actually clicked in the current viewer. For most field types, it is the content element of the widget, such as `<input>`, `<select>` or `<textarea>`.

The element is managed by the viewer. You can read it or attach application-side listeners to it, but do not replace or remove it.

### style

The layout information of the widget in the PDF page. The type is [`WidgetStyle`]({{ site.api }}interface/widgetstyle.html).

## Remark

- Only widgets that accept clicks trigger the event. For example, a read-only widget cannot be clicked, so no event is triggered.
- The event only notifies the click. It does not change the field value and does not trigger the `formFieldModified` event.

## Related

- [`EditViewer.formWidgetClicked`]({{ site.api }}class/editviewer.html#formwidgetclicked)
- [`FieldElement`]({{ site.api }}interface/fieldelement.html)
- [`WidgetStyle`]({{ site.api }}interface/widgetstyle.html)
