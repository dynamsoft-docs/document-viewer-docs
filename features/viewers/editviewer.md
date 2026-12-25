---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer Features - Edit Viewer
keywords: Documentation, Dynamsoft Document Viewer, Features, Edit Viewer
breadcrumbText: Edit Viewer
description: Dynamsoft Document Viewer Documentation Features, Edit Viewer
permalink: /features/viewers/editviewer.html
---

# Edit Viewer

Edit Viewer is used to edit the pages in a document, such as rotating, cropping, filtering, annotating, filling PDF forms, etc. as well as adjusting the layout of the display.

- [Default user interface]({{ site.ui }}default_ui.html#edit-viewer)
- [Default viewer configuration]({{ site.viewer }}viewerconfig.html#edit-viewer)

```typescript
const editViewer = new Dynamsoft.DDV.EditViewer({
    container: document.getElementById("viewer"),
});
editViewer.openDocument("docUid"); // Open a document which has pages
```

## Edit pages

### Rotate

The method [`rotate()`]({{ site.api }}class/editviewer.html#rotate) is used to rotate the pages in the edit viewer.

**Use cases**

- Rotate the current page 90 degrees counterclockwise.

    ```typescript
    editViewer.rotate(-90);
    ```

- Rotate all pages 90 degrees clockwise.

    ```typescript
    const pageCount = editViewer.getPageCount();
    editViewer.rotate(90,[...Array(pageCount).keys()]);
    ```

### Crop 

The method [`crop()`]({{ site.api }}class/editviewer.html#crop) is used to crop the pages. If the rectangle selection exceeds the bounds of the page, it won't take effect.

**Use cases**

- Crop the current page with the specified rectangle.

    ```typescript
    const rect = {
        left: 100,
        top: 100,
        width: 200,
        height: 200,
    };
    editViewer.crop(rect); 
    ```

- Crop all pages with the specified rectangle.

    ```typescript
    const pageCount = editViewer.getPageCount(); 
    const rect = {
        left: 100,
        top: 100,
        width: 200,
        height: 200,
    };
    editViewer.crop(rect,[...Array(pageCount).keys()]); 
    ```

### Undo/redo

Rotating and cropping operations can be undone and redone in the edit viewer by using [`undo()`]({{ site.api }}class/editviewer.html#undo) and [`redo()`]({{ site.api }}class/editviewer.html#redo).

```typescript
// Undo
editViewer.undo();

// Redo
editViewer.redo();
```

## Adjust display layout of pages

### Zoom in/out

To zoom in or zoom out, the property [`zoom`]({{ site.api }}class/editviewer.html#zoom) can help.

```typescript
//Actual size
editViewer.zoom = 1;

//Twice the actual size
editViewer.zoom = 2; 

//10% the actual size
editViewer.zoom = 0.1;
```

### Display mode

The pages can be displayed in continuous scrolling mode or page by page mode. [`displayMode`]({{ site.api }}class/editviewer.html#displaymode) is used to switch the different display modes.

```typescript
// Display the pages page by page
editViewer.displayMode = "single";

// Display the pages continuously
editViewer.displayMode = "continuous";
```

### Fit mode

[`fitMode`]({{ site.api }}class/editviewer.html#fitmode) can help to change the fit mode of the viewer.

```typescript
// Fit Width
editViewer.fitMode = "width";

// Fit Height
editViewer.fitMode = "height";

// Fit Window
editViewer.fitMode = "window";

// Actual Size
editViewer.fitMode = "actualSize";
```

## Built-in thumbnail

Each edit viewer has a built-in thumbnail, as you may know, an [`IBrowseViewer`]({{ site.api }}interface/ibrowseviewer.html) object represents the thumbnail object in edit viewer. When you create an `editViewer` instance, the `editViewer.thumbnail` object will be generated at the same time.

**Use case**

Show/hide thumbnail.

```typescript
// Show thumbnail
editViewer.thumbnail.show();

// Hide thumbnail
editViewer.thumbnail.hide();
```

## Annotation feature

This feature requires the annotation [plugin](/features/plugins-and-on-demand-loading.md).

### Create and edit annotation(s) via programming

Please refer to [Annotation Management]({{ site.features }}datamanagement/annotmanagement.html).

### Create annotation(s) via UI

When [`toolMode`]({{ site.api }}class/editviewer.html#toolmode) is set to `annotation`, you can use the mouse to draw corresponding annotations on the page which is displayed in the Edit Viewer if [`annotationMode`]({{ site.api }}class/editviewer.html#annotationmode) is set to `rectangle` or similar annotation type modes.

For example, if you set the code snippet below,

```typescript
editViewer.toolMode = "annotation";
editViewer.annotationMode = "rectangle";
```
you can draw a rectangle annotation via mouse pointer on page now.

After completing an annotation drawing interaction, please note that the `toolMode` automatically switches to `pan`, unless the `annotationMode` is set to `select`, `erase`, or `ink` mode.

Annotations drawn through the UI come with predefined default styles. If you intend to customize these default styles, please refer to [how to customize the default annotation style]({{ site.viewer }}customize.html#default-annotation-style). 

### Select annotation(s) on the current page

**Use cases**

- Select all annotations on the current page using [`getAnnotationsByPage()`]({{ site.api }}class/annotationmanager.html#getannotationsbypage) and [`selectAnnotations()`]({{ site.api }}class/editviewer.html#selectannotations).

    ```typescript
    const curPageUid = editViewer.getCurrentPageUid(); // Get the page uid of current page in the edit viewer

    const annotations = Dynamsoft.DDV.annotationManager.getAnnotationsByPage(curPageUid);

    const annotationUids = annotations.map(obj=>obj.uid);

    editViewer.selectAnnotations(annotationUids);
    ```

### Get selected annotation(s)

Using [`getSelectedAnnotations`]({{ site.api }}class/editviewer.html#getselectedannotations).

```typescript
const annotations = editViewer.getSelectedAnnotations();
```

## Form filling

Edit Viewer renders the controls of PDF form fields. Use [`FormManager`]({{ site.api }}class/formmanager.html) to query fields and update their values or other properties, and use [`getFieldElements()`]({{ site.api }}class/editviewer.html#getfieldelements) and [`goToField()`]({{ site.api }}class/editviewer.html#gotofield) to locate the rendered controls. The `formWidgetClicked` event reports clicks on the controls. This feature requires the form [plugin](/features/plugins-and-on-demand-loading.md).

```typescript
const fields = Dynamsoft.DDV.formManager.getFields(editViewer.currentDocument.uid);
```

Form controls are only displayed in Edit Viewer, and users can interact with them only in `pan` mode. See [Form Management]({{ site.features }}datamanagement/form-management.html) for details.