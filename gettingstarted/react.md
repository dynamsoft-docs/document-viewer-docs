---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: React Document Viewer - Dynamsoft Document Viewer Documentation
keywords: Documentation, Dynamsoft Document Viewer, PDF, Getting Started, React
breadcrumbText: React
description: Learn how to integrate Dynamsoft Document Viewer into your React project with this step-by-step guide.
---

# How to Integrate Document Viewer into a React Project

This guide will show you how to integrate Dynamsoft Document Viewer into a React project.

You can download the sample on GitHub:

![Download](/assets/imgs/download.png)[React Helloworld](https://github.com/Dynamsoft/document-viewer-samples/tree/main/hello-world/react-vite)

## Preparation

Make sure you have node installed.

## New Project

Create a new React project.

```bash
npm create vite@latest ddv-react -- --template react
cd ddv-react
```

## Add Dependencies

Install Dynamsoft Document Viewer.

```bash
npm install dynamsoft-document-viewer
```

> [!NOTE]
> The JavaScript and CSS files of the SDK are bundled by Vite through the `import` statements below. The WASM engine resources are loaded from the jsDelivr CDN by default. If you want to serve the resources from your own server, please refer to [Hosting SDK Resources Yourself]({{ site.gettingstarted }}self_host_resources.html).
>
> The engine files must match the version of the installed package. Otherwise, the SDK reports error `-80053`. Before you deploy your app, replace `@latest` in `engineResourcePath` with the installed version, for example `@5.1.0`. When you upgrade the package, change this version too.

## Create a Document Viewer Component

1. Create a viewer component file under `src/components/Viewer.jsx`.

2. Add the following content in the component file. It will bind Edit Viewer to a container. A license is set here. You can apply for a 30-day trial on [this page](https://www.dynamsoft.com/customer/license/trialLicense?product=ddv&deploymenttype=browser).

   ```jsx
   import { useEffect } from 'react'
   import { DDV } from 'dynamsoft-document-viewer'
   import { AnnotationPlugin } from 'dynamsoft-document-viewer/annotation'
   import { FormPlugin } from 'dynamsoft-document-viewer/form'
   import 'dynamsoft-document-viewer/dist/ddv.css'
   import './Viewer.css'

   export default function Viewer() {
     const init = async (cancelled) => {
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

   `Viewer.css`:

   ```css
   #container {
     width: 100%;
     height: 100%;
   }
   ```

> [!NOTE]
> - The form plugin depends on the annotation plugin, so it must be installed after it. Both plugins must be installed before creating any viewer or document. See [Plugins and On-Demand Loading](/features/plugins-and-on-demand-loading.md) for more details.
> - Call `DDV.unload()` in the cleanup function to release all DDV resources when the component is unmounted.
> - In development mode, React Strict Mode runs the effect twice. The `cancelled` flag prevents a second viewer.

## Use the Document Viewer Component

Open `App.jsx` and add the viewer component.

```jsx
import './App.css'
import Viewer from './components/Viewer'

function App() {
  return (
    <>
      <h1>Hello World for React</h1>
      <Viewer />
    </>
  )
}

export default App
```

`App.css`:

```css
html,
body {
  width: 100%;
  height: 100%;
}

body {
  margin: 0px;
  padding: 0px 8px 8px 8px;
  box-sizing: border-box;
}

#root {
  width: 100%;
  height: 100%;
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
