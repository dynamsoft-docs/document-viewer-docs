---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer FAQ - How to Prevent PDF Download and Printing
keywords: Documentation, Dynamsoft Document Viewer, DDV, FAQ, prevent PDF download, disable download button, disable print button, saveToPdf, secure PDF viewer
breadcrumbText: How to Prevent PDF Download
description: Learn how to prevent users from downloading or printing PDFs in Dynamsoft Document Viewer by removing the Download and Print buttons, blocking save APIs, and protecting documents on the server.
permalink: /faq/prevent-pdf-download.html
---

# How to prevent users from downloading or printing a PDF in Dynamsoft Document Viewer

Dynamsoft Document Viewer (DDV) renders documents in the browser. Its default `EditViewer` toolbar contains **Download** and **Print** buttons, and the [`IDocument`]({{ site.api }}interface/idocument/index.html) object exposes `saveToPdf()`, `saveToPng()`, `saveToJpeg()`, `saveToTiff()`, and `print()` methods.

You can remove the buttons and disable these methods. For most applications, this is enough to stop ordinary users from downloading or printing the document: the controls are no longer visible, and casual attempts through the browser console are blocked. It is not designed to stop determined users, because if the browser can render the document, the data is already available to the page. This article explains the client-side controls and when you need server-side protection.

**Quick answer:** Remove `Dynamsoft.DDV.Elements.Download` and `Dynamsoft.DDV.Elements.Print` from the `EditViewer` UI config, and replace the document save/print methods with blocking functions. These client-side controls are usually sufficient for preventing ordinary users from downloading the PDF. If the document is highly sensitive, also authenticate every document request, avoid exposing the original PDF, and watermark or rasterize the pages on the server.

## Remove the Download and Print buttons from EditViewer

The default desktop toolbar includes `Download` and `Print`; the mobile toolbar includes `Download`. Because their positions differ between layouts, remove them recursively instead of hard-coding array indexes.

```javascript
const ddv = Dynamsoft.DDV;

function removeDownloadAndPrint(element) {
    if (!element) {
        return element;
    }

    const type = typeof element === "string" ? element : element.type;

    if (
        type === ddv.Elements.Download ||
        type === ddv.Elements.Print
    ) {
        return null;
    }

    if (typeof element === "object" && Array.isArray(element.children)) {
        element.children = element.children
            .map(removeDownloadAndPrint)
            .filter(Boolean);
    }

    return element;
}

const uiConfig = ddv.getDefaultUiConfig("editViewer");
removeDownloadAndPrint(uiConfig);

const editViewer = new ddv.EditViewer({
    container: "viewer",
    uiConfig,
});
```

If the viewer has already been created, update its current UI config instead:

```javascript
const uiConfig = editViewer.getUiConfig();
removeDownloadAndPrint(uiConfig);
editViewer.updateUiConfig(uiConfig);
```

See [`getDefaultUiConfig()`]({{ site.api }}namespace/ddv.html#static-getdefaultuiconfig), [`UiConfig`]({{ site.api }}interface/uiconfig.html), and the [default EditViewer UI]({{ site.ui }}default_ui.html) for details.

## Disable PDF save and print APIs on every document

Removing toolbar buttons only hides the UI. A user can still open the browser console and call the document APIs directly, for example:

```javascript
const doc = Dynamsoft.DDV.documentManager.getAllDocuments()[0];
await doc.saveToPdf(); // Returns a PDF Blob
```

To make casual API use harder, lock the save and print methods on each document. Register the guard after `Dynamsoft.DDV.Core.init()` and before creating or loading documents.

> The built-in Download and Print elements call DDV's internal save and print services, so patching `IDocument` methods alone does not disable the toolbar buttons. Remove the elements from `uiConfig` as shown above and use the API guard as an additional layer.

```javascript
const documentManager = Dynamsoft.DDV.documentManager;

const blockSave = () => Promise.reject(new Error("Downloading is disabled."));
const blockPrint = () => false;

function lockDocument(doc) {
    if (!doc) {
        return;
    }

    doc.saveToPdf = blockSave;
    doc.saveToPng = blockSave;
    doc.saveToJpeg = blockSave;
    doc.saveToTiff = blockSave;
    doc.print = blockPrint;
}

// Lock documents that already exist.
documentManager.getAllDocuments().forEach(lockDocument);

// Lock documents created later, such as those created by the Load button.
documentManager.on("documentCreated", (event) => {
    lockDocument(documentManager.getDocument(event.docUid));
});
```

For ordinary users, this guard makes downloading through the viewer and the public API impractical. It will not stop a determined user: they can modify the JavaScript, call the original prototype method, read the rendered canvas, or inspect network traffic.

## Does overriding getAllDocuments prevent PDF downloads?

No. Overriding [`documentManager.getAllDocuments()`]({{ site.api }}class/documentmanager.html#getalldocuments) so that it returns an empty array hides only one way to reach the document objects. On its own it does not prevent ordinary users from downloading, because the Download button is still visible and other references remain:

```javascript
// Not recommended as a security measure.
Dynamsoft.DDV.documentManager.getAllDocuments = () => [];
```

The document can still be reached through other references:

- `Dynamsoft.DDV.documentManager.getDocument(docUid)` returns the document object.
- `editViewer.currentDocument` returns the document currently opened in the viewer.
- The document's `saveToPdf()`, `saveToPng()`, `saveToJpeg()`, `saveToTiff()`, and `print()` methods remain callable through those references unless you lock them as shown above.
- The PDF data is already in browser memory, and the rendered pages can be captured from the canvas.
- Other DDV features or your own application code may depend on `getAllDocuments()`, so overriding it can break document management.

For ordinary users, the practical combination is to remove the Download and Print buttons and lock the document methods as shown above. This is usually sufficient for normal document-viewing scenarios, but it is still not an access-control mechanism.

## Can users still print with Ctrl+P?

Yes. Removing the **Print** button does not disable the browser's own print command. You can add a print stylesheet to hide the viewer when the browser print dialog is used. For ordinary users, this is usually enough to prevent printing through `Ctrl+P`:

```css
@media print {
    .ddv-edit-viewer-desktop,
    .ddv-edit-viewer-mobile {
        display: none !important;
    }
}
```

Test the rule in the browsers you support. It prevents the viewer content from appearing in a normal browser print, but it does not prevent screenshots, screen recording, or a user who changes the CSS in DevTools. If you mount the viewer in a Shadow DOM, add the rule to the Shadow Root's stylesheet instead; see [How to use Dynamsoft Document Viewer in a Shadow DOM]({{ site.faq }}shadowdom.html).

## Complete example: load a PDF and disable downloading

The following page downloads a PDF from the URL stored in `pdfUrl` (`./demo.pdf` by default), opens it in `EditViewer`, removes the Download and Print buttons, and blocks the document save and print APIs. Replace the license key and `pdfUrl` with your own values.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DDV - Prevent PDF Download</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/ddv.css">
    <style>
        html,
        body {
            width: 100%;
            height: 100%;
            margin: 0;
            padding: 0;
        }

        #viewer {
            width: 100%;
            height: 100%;
        }

        /* Hide the viewer when the user presses Ctrl+P. */
        @media print {
            .ddv-edit-viewer-desktop,
            .ddv-edit-viewer-mobile {
                display: none !important;
            }
        }
    </style>
    <script src="https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/ddv.js"></script>
</head>
<body>
    <div id="viewer"></div>

    <script>
        (async () => {
            const ddv = Dynamsoft.DDV;

            // 1. Initialize DDV.
            // Public trial license, valid for 24 hours.
            ddv.Core.license = "DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9";
            ddv.Core.engineResourcePath =
                "https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/engine";
            await ddv.Core.init();

            // 2. Remove Download and Print from the default EditViewer UI.
            const removeDownloadAndPrint = (element) => {
                if (!element) {
                    return element;
                }

                const type =
                    typeof element === "string" ? element : element.type;

                if (
                    type === ddv.Elements.Download ||
                    type === ddv.Elements.Print
                ) {
                    return null;
                }

                if (
                    typeof element === "object" &&
                    Array.isArray(element.children)
                ) {
                    element.children = element.children
                        .map(removeDownloadAndPrint)
                        .filter(Boolean);
                }

                return element;
            };

            const uiConfig = ddv.getDefaultUiConfig("editViewer");
            removeDownloadAndPrint(uiConfig);

            // 3. Disable the document save and print APIs.
            const documentManager = ddv.documentManager;

            const blockSave = () =>
                Promise.reject(new Error("Downloading is disabled."));
            const blockPrint = () => false;

            const lockDocument = (doc) => {
                if (!doc) {
                    return;
                }

                doc.saveToPdf = blockSave;
                doc.saveToPng = blockSave;
                doc.saveToJpeg = blockSave;
                doc.saveToTiff = blockSave;
                doc.print = blockPrint;
            };

            // Lock existing documents.
            documentManager.getAllDocuments().forEach(lockDocument);

            // Lock documents created later.
            documentManager.on("documentCreated", ({ docUid }) => {
                lockDocument(documentManager.getDocument(docUid));
            });

            // 4. Create the EditViewer with the modified UI config.
            const editViewer = new ddv.EditViewer({
                container: "viewer",
                uiConfig,
            });

            // 5. Download a PDF and open it.
            // Replace this with the URL of your PDF. If the PDF is on a
            // different origin, that origin must allow CORS, or you can use
            // a relative URL such as "./demo.pdf" and host the file next to
            // this page.
            const pdfUrl = "./demo.pdf";
            const response = await fetch(pdfUrl);

            if (!response.ok) {
                throw new Error(
                    `Failed to download the sample PDF: ${response.status}`
                );
            }

            const pdfBlob = await response.blob();
            const doc = documentManager.createDocument({
                name: "prevent-download-demo",
            });

            await doc.loadSource(pdfBlob);
            editViewer.openDocument(doc.uid);
        })().catch((error) => {
            console.error(error);
        });
    </script>
</body>
</html>
```

Change `pdfUrl` in the sample to the URL of your PDF. If the PDF is served from a different origin, that server must allow CORS. In production, fetch the PDF from your own authenticated endpoint instead.

Place `demo.pdf` next to the HTML file and serve the folder over HTTP. Opening the page directly from the file system can block `fetch()` because of the browser's local-file policy.

To verify that the API guard is active, run the following in the browser console. It should reject with `Downloading is disabled.`:

```javascript
const doc = Dynamsoft.DDV.documentManager.getAllDocuments()[0];
await doc.saveToPdf();
```

The reader should no longer see the Download or Print buttons, and the document APIs cannot be used to save a PDF through the normal `IDocument` interface. As explained above, this prevents ordinary users from downloading the file, but it is not designed to stop someone who modifies the page or inspects the network traffic.

## When do you need server-side protection?

The client-side controls above are sufficient for typical use cases. If the document is highly sensitive, or you need to stop determined users, add server-side controls:

- **Authorize every request.** Serve documents from an authenticated endpoint and verify that the current user may access that specific document. For highly sensitive documents, do not rely on hidden buttons or disabled APIs alone for access control.
- **Do not expose a public PDF URL.** Avoid static links and `<iframe>` or `<embed>` elements that point directly to the PDF. Stream the content through a short-lived, user-bound token that is validated server-side.
- **Rasterize or downscale pages.** Send page images instead of the original PDF, optionally at a reduced resolution. This removes the searchable and editable copy, although the page images can still be captured or OCRed.
- **Add per-session watermarks.** Render a visible watermark containing the user ID, email, IP address, or timestamp. Apply it server-side so it cannot be removed by editing the DOM or CSS.
- **Disable caching for sensitive files.** Use `Cache-Control: no-store` and avoid storing sensitive documents in browser or CDN caches.
- **Treat PDF passwords and permission flags as deterrents.** Owner passwords, print restrictions, and copy restrictions can be removed by many PDF tools.
- **Consider DRM for high-value content.** No browser-based viewer can prevent screenshots or a camera pointed at the screen.

For general document-viewing applications, the front-end controls in this article are usually enough. If your organization requires strong protection, combine server-side authorization, short-lived access tokens, per-user watermarking, and an appropriate DRM solution.

## Related

- [`EditViewer`]({{ site.api }}class/editviewer.html)
- [`getDefaultUiConfig()`]({{ site.api }}namespace/ddv.html#static-getdefaultuiconfig)
- [`IDocument.saveToPdf()`]({{ site.api }}interface/idocument/index.html#savetopdf)
- [`DocumentManager.getAllDocuments()`]({{ site.api }}class/documentmanager.html#getalldocuments)
- [Default User Interface]({{ site.ui }}default_ui.html)
- [Built-in Elements]({{ site.ui }}default_elements.html)
- [Customize Elements]({{ site.ui }}customize/elements.html)
