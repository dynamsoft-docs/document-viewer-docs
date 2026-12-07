---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface FormFieldModifiedEvent
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface FormFieldModifiedEvent
breadcrumbText: Interface FormFieldModifiedEvent
description: Dynamsoft Document Viewer Documentation API Reference Interface FormFieldModifiedEvent Page
permalink: /api/interface/formfieldmodifiedevent.html
---

# FormFieldModifiedEvent

The event object of the `formFieldModified` event of [`FormManager`]({{ site.api }}class/formmanager.html#formfieldmodified).

## Syntax

```typescript
interface FormFieldModifiedEvent {
  fieldUid: string;
  newFieldProps: EditableFieldProps;
  oldFieldProps: EditableFieldProps;
}
```

## Attributes

### fieldUid

The uid of the modified field.

### newFieldProps

The field properties after the modification. The type is [`EditableFieldProps`]({{ site.api }}interface/editablefieldprops.html).

### oldFieldProps

The field properties before the modification. The type is [`EditableFieldProps`]({{ site.api }}interface/editablefieldprops.html).

## Remark

- The event is triggered when the user commits a value through a form control or when [`FormManager.setFieldProps()`]({{ site.api }}class/formmanager.html#setfieldprops) actually changes the field. An update that does not change the field does not trigger the event.
- `oldFieldProps` and `newFieldProps` only contain the editable properties. To get the complete field snapshot, call [`FormManager.getFieldByUid()`]({{ site.api }}class/formmanager.html#getfieldbyuid) with `fieldUid`.

## Related

- [`FormManager.formFieldModified`]({{ site.api }}class/formmanager.html#formfieldmodified)
- [`EditableFieldProps`]({{ site.api }}interface/editablefieldprops.html)
- [`FormField`]({{ site.api }}interface/formfield.html)
