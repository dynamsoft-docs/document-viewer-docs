---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer FAQ - How to Use DDV in a Shadow DOM
keywords: Documentation, Dynamsoft Document Viewer, FAQ, Shadow DOM
breadcrumbText: How to Use DDV in a Shadow DOM
description: Dynamsoft Document Viewer Documentation FAQ - How to use Dynamsoft Document Viewer in a Shadow DOM
permalink: /faq/shadowdom.html
---

# How to use Dynamsoft Document Viewer in a Shadow DOM

Dynamsoft Document Viewer supports mounting viewers inside a Shadow DOM. This article explains how to set it up and why the SDK stylesheet must be loaded before the viewer is created.

## Container requirements

The `container` option of a viewer accepts either an element ID string or an `HTMLElement`. It does not accept a `ShadowRoot`.

- When an ID string is passed, the viewer looks up the element with `document.getElementById()`. This only searches the main document, so it cannot find elements inside a Shadow Root.
- In a Shadow DOM, get the mount element from the Shadow Root yourself and pass it as an `HTMLElement`.

## Steps

1. Add `ddv.css` to the Shadow Root with a `<link>` element.
2. Create the mount element for the viewer inside the Shadow Root.
3. Wait for `ddv.css` to finish loading.
4. Create the viewer with the mount element.

### Why wait for ddv.css to load?

Browsers do not register `@font-face` rules declared in a Shadow DOM stylesheet. DDV registers its icon font manually by reading the font declarations from `ddv.css` in the Shadow Root when the viewer is created. If the viewer is created before the stylesheet has loaded, the declarations are not available yet, and the icon fonts can appear as boxes or garbled characters.

## Example

HTML:

```html
<div id="ddv-host" style="width: 100%; height: 600px;"></div>
```

TypeScript:

```typescript
const host = document.getElementById("ddv-host")!;
const shadowRoot = host.attachShadow({ mode: "open" });

const ddvCssUrl = "https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/ddv.css";

const styleLink = document.createElement("link");
styleLink.rel = "stylesheet";
styleLink.href = ddvCssUrl;
styleLink.crossOrigin = "anonymous";

const cssReady = new Promise<void>((resolve, reject) => {
  styleLink.addEventListener("load", () => resolve(), { once: true });
  styleLink.addEventListener(
    "error",
    () => reject(new Error(`Failed to load DDV CSS: ${ddvCssUrl}`)),
    { once: true },
  );
});

const mount = document.createElement("div");
mount.id = "ddv-viewer";
mount.style.width = "100%";
mount.style.height = "100%";

shadowRoot.append(styleLink, mount);
await cssReady;

const editViewer = new Dynamsoft.DDV.EditViewer({
  container: mount,
});
```

## Warning

If the viewer is created inside a Shadow Root before the DDV CSS is fully appended, a warning is reported:

- `-80330`: The viewer has been created in a shadow root without its CSS fully appended, so it may not be styled correctly.

Make sure `ddv.css` is added to the same Shadow Root and has loaded before creating the viewer.

## Related

- [`EditViewer`]({{ site.api }}class/editviewer.html)
- [Error List]({{ site.api }}errorlist.html)
