---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface FormFieldOption
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface FormFieldOption
breadcrumbText: Interface FormFieldOption
description: Dynamsoft Document Viewer Documentation API Reference Interface FormFieldOption Page
permalink: /api/interface/formfieldoption.html
---

# FormFieldOption

An option of a `combobox` or `listbox` form field. It is used by the `options` attribute of [`FormField`]({{ site.api }}interface/formfield.html).

## Syntax

```typescript
interface FormFieldOption {
  value: string;
  label: string;
}
```

## Attributes

### value

The actual value of the option. It is the value used by the field data and by [`FormManager.setFieldProps()`]({{ site.api }}class/formmanager.html#setfieldprops).

### label

The text displayed for the option.

## Remark

- For `checkbox` and `radio` fields, `options` is a `string[]` of state values instead of an array of `FormFieldOption` objects.

## Related

- [`FormField`]({{ site.api }}interface/formfield.html)
- [`EditableFieldProps`]({{ site.api }}interface/editablefieldprops.html)
