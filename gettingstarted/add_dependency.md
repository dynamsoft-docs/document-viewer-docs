---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer Getting Started - Adding the Dependency
keywords: Documentation, Dynamsoft Document Viewer, Getting Started, Adding the dependency
breadcrumbText: Adding the Dependency
description: Dynamsoft Document Viewer Documentation Getting Started, Adding the dependency
permalink: /gettingstarted/add_dependency.html
---

# Adding the Dependency

To use the SDK, we need to include the package below.

- `dynamsoft-document-viewer`: Required, it provides functions to create the viewers.

It has several plugins that we can load on demand. Check [Plugins and On-Demand Loading](/features/plugins-and-on-demand-loading.md) to learn more.

## Use a CDN

The simplest way to include the SDK is to use either the [jsDelivr](https://jsdelivr.com/) or [UNPKG](https://unpkg.com/) CDN.

- jsDelivr

  ```html
  <script src="https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/ddv.js"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/ddv.css">
  ```

  With plugins:

  ```html
  <script src="https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/plugins/ddv-plugin-camera.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/plugins/ddv-plugin-annotation.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/plugins/ddv-plugin-image-pdf.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/plugins/ddv-plugin-form.js"></script>
  ```

- UNPKG

  ```html
  <script src="https://unpkg.com/dynamsoft-document-viewer@latest/dist/ddv.js"></script>
  <link rel="stylesheet" href="https://unpkg.com/dynamsoft-document-viewer@latest/dist/ddv.css">
  ```

  With plugins:

  ```html
  <script src="https://unpkg.com/dynamsoft-document-viewer@latest/dist/plugins/ddv-plugin-camera.js"></script>
  <script src="https://unpkg.com/dynamsoft-document-viewer@latest/dist/plugins/ddv-plugin-annotation.js"></script>
  <script src="https://unpkg.com/dynamsoft-document-viewer@latest/dist/plugins/ddv-plugin-image-pdf.js"></script>
  <script src="https://unpkg.com/dynamsoft-document-viewer@latest/dist/plugins/ddv-plugin-form.js"></script>
  ```

## Install the npm package

For projects using a bundler (such as Vite, Angular CLI or Next.js), install the SDK from npm or yarn:

- npm

  ```cmd
  npm install dynamsoft-document-viewer@latest
  ```

- yarn

  ```cmd
  yarn add dynamsoft-document-viewer@latest
  ```

Then import the SDK and its stylesheet:

```typescript
import { DDV } from 'dynamsoft-document-viewer';
import "dynamsoft-document-viewer/dist/ddv.css";
```

With plugins, import them from their subpaths:

```typescript
import { CameraPlugin } from 'dynamsoft-document-viewer/camera';
import { AnnotationPlugin } from 'dynamsoft-document-viewer/annotation';
import { ImagePdfParserPlugin } from 'dynamsoft-document-viewer/imagePdf';
import { FormPlugin } from 'dynamsoft-document-viewer/form';
```

> [!NOTE]
> By default, the WASM engine resources are still loaded from the jsDelivr CDN through `Dynamsoft.DDV.Core.engineResourcePath`. See [Hosting SDK Resources Yourself]({{ site.gettingstarted }}self_host_resources.html) if you want to serve all the SDK files from your own server.

## Host the SDK yourself

Instead of using a CDN, you can download the SDK and host the files on your own website/server, and include them with `<script>` tags or bundle them with your project. Please refer to [Hosting SDK Resources Yourself]({{ site.gettingstarted }}self_host_resources.html) for the complete guide, including how to set `engineResourcePath` and how to copy the resources in React, Vue, Angular and Next.js projects.

## Use Plugins

To actually use the plugins, you also need to run the following JavaScript code.

When using `<script>` tags, the plugin scripts register the plugin classes on the `Dynamsoft.DDV` namespace:

```js
Dynamsoft.DDV.use(Dynamsoft.DDV.AnnotationPlugin);
Dynamsoft.DDV.use(Dynamsoft.DDV.CameraPlugin);
Dynamsoft.DDV.use(Dynamsoft.DDV.ImagePdfParserPlugin);
Dynamsoft.DDV.use(Dynamsoft.DDV.FormPlugin);
```

When using npm imports:

```ts
import { DDV } from 'dynamsoft-document-viewer';
import { AnnotationPlugin } from 'dynamsoft-document-viewer/annotation';
import { CameraPlugin } from 'dynamsoft-document-viewer/camera';
import { ImagePdfParserPlugin } from 'dynamsoft-document-viewer/imagePdf';
import { FormPlugin } from 'dynamsoft-document-viewer/form';

DDV.use(AnnotationPlugin);
DDV.use(CameraPlugin);
DDV.use(ImagePdfParserPlugin);
DDV.use(FormPlugin);
```

> [!NOTE]
> The form plugin must be installed after the annotation plugin. Please refer to [Plugins and On-Demand Loading](/features/plugins-and-on-demand-loading.md) for more details.

> [!NOTE]
> All plugins must be installed before creating any viewer or document (since v5.1.0).
