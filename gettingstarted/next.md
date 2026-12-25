---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Next.js Document Viewer - Dynamsoft Document Viewer Documentation
keywords: Documentation, Dynamsoft Document Viewer, PDF, Getting Started, Next.js
breadcrumbText: Next.js
description: Learn how to integrate Dynamsoft Document Viewer into your Next.js project with this step-by-step guide.
---

# How to Integrate Document Viewer into a Next.js Project

This guide will show you how to integrate Dynamsoft Document Viewer into a Next.js (App Router) project.

You can download the sample on GitHub:

![Download](/assets/imgs/download.png)[Next.js Helloworld](https://github.com/Dynamsoft/document-viewer-samples/tree/main/hello-world/next)

## Preparation

Make sure you have node installed.

## New Project

Create a new Next.js project with TypeScript, App Router and the `src/` directory. The `--src-dir` option enables the `src/` directory, which is off by default.

```bash
npx create-next-app@latest ddv-next --src-dir
cd ddv-next
```

## Add Dependencies

Install Dynamsoft Document Viewer.

```bash
npm install dynamsoft-document-viewer
```

> [!NOTE]
> The JavaScript and CSS files of the SDK are bundled by Next.js through the `import` statements below. The WASM engine resources are loaded from the jsDelivr CDN by default. If you want to serve the resources from your own server, please refer to [Hosting SDK Resources Yourself]({{ site.gettingstarted }}self_host_resources.html).
>
> The engine files must match the version of the installed package. Otherwise, the SDK reports error `-80053`. Before you deploy your app, replace `@latest` in `engineResourcePath` with the installed version, for example `@5.1.0`. When you upgrade the package, change this version too.

Replace `next.config.ts` with the following `next.config.js`:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: false,
  output: 'export',
  images: {
    unoptimized: true,
  },
}

module.exports = nextConfig
```

> [!NOTE]
> Next.js renders components on the server first, while Dynamsoft Document Viewer can only run in the browser. The viewer component is therefore loaded only on the client side using `next/dynamic` with `ssr: false`, as shown below. React Strict Mode is disabled in this sample to avoid the SDK being initialized twice by the double-invoked effects in development mode; if Strict Mode is enabled, make sure the initialization is properly cancelled and `DDV.unload()` is called on cleanup (the component below already handles this).

## Create a Document Viewer Component

1. Create a viewer component file under `src/app/viewerComponent/Viewer.tsx`.

2. Add the following content in the component file. It will bind Edit Viewer to a container. A license is set here. You can apply for a 30-day trial on [this page](https://www.dynamsoft.com/customer/license/trialLicense?product=ddv&deploymenttype=browser).

   ```tsx
   import { useEffect } from 'react'
   import { DDV } from 'dynamsoft-document-viewer'
   import { AnnotationPlugin } from 'dynamsoft-document-viewer/annotation'
   import { FormPlugin } from 'dynamsoft-document-viewer/form'
   import './viewer.css'
   import 'dynamsoft-document-viewer/dist/ddv.css'

   export default function Viewer() {
     const init = async (cancelled: { value: boolean }) => {
       DDV.on('error', (e) => {
         alert(e.message)
       })

       // Public trial license which is valid for 24 hours
       // You can request a 30-day trial key from https://www.dynamsoft.com/customer/license/trialLicense?product=ddv&deploymenttype=browser
       DDV.Core.license = 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9'
       DDV.Core.engineResourcePath = 'https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/engine'
       // Use DDV Plugin
       // DDV.use registers plugins; it is not a React hook.
       // eslint-disable-next-line react-hooks/rules-of-hooks
       DDV.use(AnnotationPlugin)
       // eslint-disable-next-line react-hooks/rules-of-hooks
       DDV.use(FormPlugin)
       // Preload DDV Resource
       await DDV.Core.init()

       if (cancelled.value) return

       new DDV.EditViewer({
         container: 'container',
       })
     }

     useEffect(() => {
       const cancelled = { value: false }
       init(cancelled)

       return () => {
         cancelled.value = true
         DDV.unload()
       }
     }, [])

     return (
       <div id="container"></div>
     )
   }
   ```

   `src/app/viewerComponent/viewer.css`:

   ```css
   #container {
     width: 100%;
     height: 100%;
   }
   ```

> [!NOTE]
> - The form plugin depends on the annotation plugin, so it must be installed after it. Both plugins must be installed before creating any viewer or document. See [Plugins and On-Demand Loading](/features/plugins-and-on-demand-loading.md) for more details.
> - Call `DDV.unload()` in the cleanup function to release all DDV resources when the component is unmounted.

## Use the Document Viewer Component

Open `src/app/page.tsx` and add the viewer component. The `"use client"` directive and `ssr: false` ensure that the viewer is only loaded in the browser.

```tsx
'use client'
import dynamic from 'next/dynamic'

const ViewerComponent = dynamic(
  () => import('./viewerComponent/Viewer'),
  {
    ssr: false,
  }
)

export default function Home() {
  return (
    <>
      <h1>Hello World for Next.js</h1>
      <ViewerComponent />
    </>
  )
}
```

Update `src/app/globals.css`:

```css
* {
  box-sizing: border-box;
  padding: 0;
  margin: 0;
}

html, body {
  width: 100%;
  height: 100%;
}

body {
  margin: 0px;
  padding: 0px 8px 8px 8px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
}
```

Run the app using the following command and you should see the viewer mounted in your application!

```bash
npm run dev
```

## Other Samples

You can find other samples on [this GitHub repo](https://github.com/Dynamsoft/document-viewer-samples/tree/main/hello-world).
