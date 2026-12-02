---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface EditableFieldProps
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface EditableFieldProps
breadcrumbText: Interface EditableFieldProps
description: Dynamsoft Document Viewer Documentation API Reference Interface EditableFieldProps Page
permalink: /api/interface/editablefieldprops.html
---

# EditableFieldProps

The properties of a form field that can be updated with [`FormManager.setFieldProps()`]({{ site.api }}class/formmanager.html#setfieldprops). All the properties are optional; a call only updates the properties that are passed in. The changes are written into the PDF when the document is saved.

## Syntax

```typescript
interface EditableFieldProps {
  value?: string | string[] | null;
  alternateName?: string;
  readonly?: boolean;
  required?: boolean;
  visible?: boolean;
}
```

## Attributes

### value

The value to write to the field. The accepted value depends on the field type:

- For `text`, `richText` and `file` fields, only a `string` is accepted.
- For `button` and `signature` fields, a `string` is accepted, but it currently has no practical effect.
- For `checkbox`, `radio` and `combobox` fields, only a `string` that is included in the field options is accepted.
- For `listbox` fields, a `string`, a `string[]` or `null` is accepted. For single-select list boxes, the first valid value in the array is used. For multi-select list boxes, invalid entries are filtered out and the valid entries are kept in order; an empty array clears the selection. A `null` value is accepted only by `listbox` and `combobox` fields and clears the selection.

### alternateName

The alternate name of the field. It is synchronized to the tooltip title of the rendered controls.

### readonly

Whether the field is read-only for direct user editing. Updating the field with `setFieldProps()` is not restricted by this attribute.

### required

Whether the field is marked as required.

### visible

Whether the widgets of the field are displayed.

## Remark

- If a property is not passed in, it stays unchanged. Passing an empty object `{}` to an existing field returns `true` without modifying the field, synchronizing the widgets, or triggering the `formFieldModified` event.
- A property whose value does not change does not trigger the `formFieldModified` event.
- A field whose type is `unknown` cannot be updated. `setFieldProps()` returns `false` in this case.
- If the properties fail validation, nothing is modified and no event is triggered. A value that can be normalized to a valid value is committed and `true` is returned. Ignored values are reported through warnings.
- Updating `value` synchronizes the rendered controls of the same field, but it does not dispatch the native DOM `change` event. Modifying the DOM elements directly does not necessarily update the field data.

## Related

- [`FormManager.setFieldProps()`]({{ site.api }}class/formmanager.html#setfieldprops)
- [`FormField`]({{ site.api }}interface/formfield.html)
- [`FormFieldModifiedEvent`]({{ site.api }}interface/formfieldmodifiedevent.html)
