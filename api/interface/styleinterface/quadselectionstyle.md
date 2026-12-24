---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface QuadSelectionStyle
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface QuadSelectionStyle
breadcrumbText: Interface QuadSelectionStyle
description: Dynamsoft Document Viewer Documentation API Reference Interface QuadSelectionStyle Page
permalink: /api/interface/styleinterface/quadselectionstyle.html
---

# QuadSelectionStyle

## Syntax

```typescript
interface QuadSelectionStyle {
    border?: string; 
    background?: string; 
    maskColor?: string; 
    ctrlBorderRadius?: string; 
    ctrlBorder?: string; 
    ctrlWidth?: string; 
    ctrlHeight?: string; 
    ctrlBackground?: string; 
    invalidCtrlBorderColor?: string; 
    invalidBorderColor?: string; 
}
```

## Attributes

### border

The border style of selection.

The border style contains three parts, borderWidth, borderStyle and borderColor.

Only takes effect when borderWidth, borderStyle, and borderColor are all set.

borderWidth only supports `px` unit.

borderStyle only supports `dashed`, `solid`.

**Example**

```typescript
border: "2px dashed red", 
```

### background

The background style of selection.

**Example**

```typescript
background: "rgba(220, 220, 220,0.5)", 
```

> ***The following attributes do not apply to `CaptureViewer` so far.***

### maskColor

The color of the mask outside the selection.

**Example**

```typescript
maskColor: "rgba(128,128,128,0.6)", 
```

### ctrlBorderRadius

The border radius of Control Points. Supports `px` and `%`.

### ctrlBorder

The border style of Control Points.

```typescript
ctrlBorder: "1px solid green", 
```

### ctrlWidth

The width of Control Points. Only supports `px` unit.

### ctrlHeight

The height of Control Points. Only supports `px` unit.

### ctrlBackground

The background style of Control Points.

### invalidCtrlBorderColor

The border color of Control Points when the selection is invalid.

### invalidBorderColor

The border color of Selection when the selection is invalid.