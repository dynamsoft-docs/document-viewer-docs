---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface FormWidget
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface FormWidget
breadcrumbText: Interface FormWidget
description: Dynamsoft Document Viewer Documentation API Reference Interface FormWidget Page
permalink: /api/interface/formwidget.html
---

# FormWidget

The information of a widget associated with a form field. It is used by the `widgets` attribute of [`FormField`]({{ site.api }}interface/formfield.html).

## Syntax

```typescript
interface FormWidget {
  uid: string;
  pageUid?: string;
}
```

## Attributes

### uid

The uid of the widget. It is unique within the current DDV runtime and can be used with the `widgetUid` option of [`EditViewer.goToField()`]({{ site.api }}class/editviewer.html#gotofield).

### pageUid

The uid of the page where the widget is located.

## Remark

- One field can be associated with multiple widgets. For example, the radio buttons of one logical field are separate widgets that share the same field value.
- Only widgets of the current document are included in the `widgets` array of a [`FormField`]({{ site.api }}interface/formfield.html).

## Related

- [`FormField`]({{ site.api }}interface/formfield.html)
- [`EditViewer.goToField()`]({{ site.api }}class/editviewer.html#gotofield)
- [`GoToFieldOptions`]({{ site.api }}interface/gotofieldoptions.html)
