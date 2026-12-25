---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Vue Document Viewer - Dynamsoft Document Viewer Documentation
keywords: Documentation, Dynamsoft Document Viewer, PDF, Getting Started, Vue
breadcrumbText: Vue
description: Learn how to integrate Dynamsoft Document Viewer into your Vue project with this step-by-step guide.
---

# How to Integrate Document Viewer into a Vue Project

This guide will show you how to integrate Dynamsoft Document Viewer into a Vue project.

You can download the sample on GitHub:

![Download](/assets/imgs/download.png)[Vue Helloworld](https://github.com/Dynamsoft/document-viewer-samples/tree/main/hello-world/vue)

## Preparation

Make sure you have node installed.

## New Project

Create a new Vue project.

```bash
npm create vite@latest ddv-vue -- --template vue-ts
cd ddv-vue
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

1. Create a viewer component file under `src/Component/Viewer.vue`.

2. Add the following content in the component file. It will bind Edit Viewer to a container. A license is set here. You can apply for a 30-day trial on [this page](https://www.dynamsoft.com/customer/license/trialLicense?product=ddv&deploymenttype=browser).

   ```html
   <!-- eslint-disable vue/multi-word-component-names -->
   <script setup lang="ts">
   import { onMounted, onUnmounted } from 'vue'
   import { DDV } from 'dynamsoft-document-viewer'
   import { AnnotationPlugin } from 'dynamsoft-document-viewer/annotation'
   import { FormPlugin } from 'dynamsoft-document-viewer/form'
   import 'dynamsoft-document-viewer/dist/ddv.css'

   onMounted(async () => {
     DDV.on('error', (e) => {
       alert(e.message)
     })

     // Public trial license which is valid for 24 hours
     // You can request a 30-day trial key from https://www.dynamsoft.com/customer/license/trialLicense?product=ddv&deploymenttype=browser
     DDV.Core.license = 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9'
     DDV.Core.engineResourcePath = 'https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/engine'
     // Use DDV Plugin
     DDV.use(AnnotationPlugin)
     DDV.use(FormPlugin)
     // Preload DDV Resource
     await DDV.Core.init()

     new DDV.EditViewer({
       container: 'container',
     })
   })

   onUnmounted(() => {
     DDV.unload()
   })
   </script>

   <template>
     <div id="container"></div>
   </template>

   <style scoped>
   #container {
     width: 100%;
     height: 100%;
   }
   </style>
   ```

> [!NOTE]
> - The form plugin depends on the annotation plugin, so it must be installed after it. Both plugins must be installed before creating any viewer or document. See [Plugins and On-Demand Loading](/features/plugins-and-on-demand-loading.md) for more details.
> - Call `DDV.unload()` in `onUnmounted` to release all DDV resources when the component is unmounted.

## Use the Document Viewer Component

Open `App.vue` and add the viewer component.

```html
<script setup lang="ts">
import Viewer from './Component/Viewer.vue'
</script>

<template>
  <h1>Hello World for Vue</h1>
  <Viewer></Viewer>
</template>

<style>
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

#app {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
}
</style>
```

Run the app using the following command and you should see the viewer mounted in your application!

```bash
npm run dev
```

## Other Samples

You can find other samples on [this GitHub repo](https://github.com/Dynamsoft/document-viewer-samples/tree/main/hello-world).
