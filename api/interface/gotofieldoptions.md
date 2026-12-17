---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface GoToFieldOptions
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface GoToFieldOptions
breadcrumbText: Interface GoToFieldOptions
description: Dynamsoft Document Viewer Documentation API Reference Interface GoToFieldOptions Page
permalink: /api/interface/gotofieldoptions.html
---

# GoToFieldOptions

The options of [`EditViewer.goToField()`]({{ site.api }}class/editviewer.html#gotofield).

## Syntax

```typescript
interface GoToFieldOptions {
  widgetUid?: string;
}
```

## Attributes

### widgetUid

The uid of the widget to navigate to. It defaults to the first widget of the field. If the uid does not match any widget of the field, the first widget is used.

## Remark

- The widget uid can be obtained from the `widgets` attribute of [`FormField`]({{ site.api }}interface/formfield.html) or from the `widgetUid` attribute of [`IFormWidgetClickedEvent`]({{ site.api }}interface/iformwidgetclickedevent.html).

## Related

- [`EditViewer.goToField()`]({{ site.api }}class/editviewer.html#gotofield)
- [`FormWidget`]({{ site.api }}interface/formwidget.html)
- [`IFormWidgetClickedEvent`]({{ site.api }}interface/iformwidgetclickedevent.html)
