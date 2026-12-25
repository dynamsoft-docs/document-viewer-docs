---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer Getting Started - Hosting SDK Resources Yourself
keywords: Documentation, Dynamsoft Document Viewer, Getting Started, Self-Hosting, engineResourcePath
breadcrumbText: Hosting SDK Resources Yourself
description: Learn how to self-host the Dynamsoft Document Viewer SDK resources (WASM engine, scripts and styles) on your own server or in your application's static assets.
permalink: /gettingstarted/self_host_resources.html
---

# Hosting SDK Resources Yourself

By default, the guides load the WASM engine resources from the jsDelivr CDN through `engineResourcePath`. You can also download the SDK and host the files on your own server (or in your application's static assets) so that the library does not depend on a third-party CDN.

## What needs to be hosted

The `dynamsoft-document-viewer` package (or the downloaded ZIP package) contains a `dist` folder:

| Item | Description |
| :--- | :--- |
| `dist/ddv.js` | The main SDK script. Required when using `<script>` tags. |
| `dist/ddv.css` | The SDK stylesheet. |
| `dist/engine/` | The WASM engine files loaded at runtime. **This is the folder that `engineResourcePath` must point to.** |
| `dist/plugins/` | Plugin scripts, e.g. `ddv-plugin-annotation.js`. Required when using `<script>` tags. |

If you bundle the SDK with a bundler (npm + `import`), the JavaScript and CSS are bundled into your application and `dist/plugins` is not needed. Only the `dist/engine` folder must be served as static assets and be accessible at runtime.

## Getting the files

- Download the JavaScript ZIP package from the [Download page](https://www.dynamsoft.com/document-viewer/downloads).
- Or install via npm / yarn:

  ```bash
  npm install dynamsoft-document-viewer@latest
  ```
  In this case, the files are located under `node_modules/dynamsoft-document-viewer/dist`.

## Step 1: Serve the files from your own server

Copy the `dist` folder (or only `engine` when using a bundler) to a directory exposed by your web server. For example, copy it to `<your-project>/public/dynamsoft-document-viewer/dist` so that it is accessible at `/dynamsoft-document-viewer/dist/...`.

Then include the files or bundle the package as described in the sections below.

## Step 2: Set engineResourcePath

Point `engineResourcePath` to the URL of the hosted `engine` folder:

```js
Dynamsoft.DDV.Core.engineResourcePath = "/dynamsoft-document-viewer/dist/engine";
```

When using npm + `import` in a bundler project:

```js
import { DDV } from "dynamsoft-document-viewer";

DDV.Core.engineResourcePath = "/dynamsoft-document-viewer/dist/engine";
```

> [!NOTE]
> - `engineResourcePath` must point to the **folder** containing the distributed WASM files (the `engine` folder), not to a single file.
> - A relative path is resolved against the page URL. An absolute path starting with `/` is resolved against the origin of your site.
> - If the resources cannot be found, error `-80052` ("Resource is not found from the specified engineResourcePath") is reported.
> - The hosted engine files must match the version of the JavaScript SDK. Otherwise error `-80053` ("The resource version at the specified engineResourcePath does not match this version of Dynamsoft Document Viewer") is reported.

## Plain JavaScript (script tags)

Copy the SDK into your project, for example to `./dynamsoft-document-viewer/dist`, and include the files with local paths:

```html
<script src="./dynamsoft-document-viewer/dist/ddv.js"></script>
<link rel="stylesheet" href="./dynamsoft-document-viewer/dist/ddv.css">
```

With plugins:

```html
<script src="./dynamsoft-document-viewer/dist/plugins/ddv-plugin-camera.js"></script>
<script src="./dynamsoft-document-viewer/dist/plugins/ddv-plugin-annotation.js"></script>
<script src="./dynamsoft-document-viewer/dist/plugins/ddv-plugin-image-pdf.js"></script>
<script src="./dynamsoft-document-viewer/dist/plugins/ddv-plugin-form.js"></script>
```

Initialize the SDK with the local `engine` folder:

```js
Dynamsoft.DDV.Core.license = "DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9"; // Public trial license which is valid for 24 hours
Dynamsoft.DDV.Core.engineResourcePath = "./dynamsoft-document-viewer/dist/engine";
Dynamsoft.DDV.use(Dynamsoft.DDV.AnnotationPlugin);
Dynamsoft.DDV.use(Dynamsoft.DDV.FormPlugin);
// Preload DDV Resource
await Dynamsoft.DDV.Core.init();
```

> [!NOTE]
> The form plugin must be installed after the annotation plugin, and all plugins must be installed before creating any viewer or document. See [Plugins and On-Demand Loading](/features/plugins-and-on-demand-loading.md) for more details.

## Bundlers and frameworks

When importing the SDK from the npm package, the JavaScript and CSS are bundled automatically. You only need to copy the `engine` resources (copying the whole `dist` folder is also fine) into a static directory, and set `engineResourcePath` accordingly.

### Vite (React / Vue)

1. Install `rollup-plugin-copy` as a dev dependency:

   ```bash
   npm install rollup-plugin-copy --save-dev
   ```

2. Add the copy plugin in `vite.config.js` (or `vite.config.ts`):

   The example is for React. For Vue, use `vue()` from `@vitejs/plugin-vue` instead of `react()`. In a TypeScript `vite.config.ts`, the types of `rollup-plugin-copy` can report `This expression is not callable`. In that case, add `// @ts-ignore` on the line above `copy({`.

   ```js
   import { defineConfig } from 'vite'
   import react from '@vitejs/plugin-react'
   import copy from 'rollup-plugin-copy'

   export default defineConfig({
     plugins: [
       copy({
         targets: [
           {
             src: 'node_modules/dynamsoft-document-viewer/dist',
             dest: 'public/dynamsoft-document-viewer',
           },
         ],
         hook: 'buildStart',
       }),
       react(),
     ],
   })
   ```

3. Set `engineResourcePath` in your viewer component:

   ```js
   DDV.Core.engineResourcePath = '/dynamsoft-document-viewer/dist/engine'
   ```

### Angular

Add the resources to the `assets` of `angular.json`:

```json
{
  "assets": [
    { "glob": "**/*", "input": "public" },
    {
      "glob": "**/*",
      "input": "node_modules/dynamsoft-document-viewer/dist",
      "output": "/dynamsoft-document-viewer/dist"
    }
  ]
}
```

Then set `engineResourcePath`:

```ts
DDV.Core.engineResourcePath = '/dynamsoft-document-viewer/dist/engine';
```

### Next.js

Copy `node_modules/dynamsoft-document-viewer/dist` into the `public` folder of your project, for example:

```bash
mkdir -p public/dynamsoft-document-viewer
cp -r node_modules/dynamsoft-document-viewer/dist public/dynamsoft-document-viewer/
```

The files under `public` are served from the root path. Then set `engineResourcePath`:

```ts
DDV.Core.engineResourcePath = '/dynamsoft-document-viewer/dist/engine';
```

> [!NOTE]
> Re-copy the folder after upgrading `dynamsoft-document-viewer` so that the hosted engine files stay in sync with the JavaScript SDK.

## Keep the versions in sync

The JavaScript SDK and the hosted `engine` resources must come from the same version. When upgrading the SDK, re-copy the `dist` folder to your server. Avoid mixing a CDN path pinned to `@latest` with an older local copy.
