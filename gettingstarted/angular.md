---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Angular Document Viewer - Dynamsoft Document Viewer Documentation
keywords: Documentation, Dynamsoft Document Viewer, PDF, Getting Started, Angular
breadcrumbText: Angular
description: Learn how to integrate Dynamsoft Document Viewer into your Angular project with this step-by-step guide.
---

# How to Integrate Document Viewer into an Angular Project

This guide will show you how to integrate Dynamsoft Document Viewer into an Angular project.

You can download the sample on GitHub:

![Download](/assets/imgs/download.png)[Angular Helloworld](https://github.com/Dynamsoft/document-viewer-samples/tree/main/hello-world/angular)

## Preparation

Make sure you have node and Angular CLI (v22 in this guide) installed.

## New Project

Create a new Angular project.

```bash
ng new ddv-angular
cd ddv-angular
```

## Add Dependencies

1. Install Dynamsoft Document Viewer.

   ```bash
   npm install dynamsoft-document-viewer
   ```

2. Modify `angular.json` to import the CSS of Dynamsoft Document Viewer.

   ```json
   {
     "styles": [
       "src/styles.css",
       "node_modules/dynamsoft-document-viewer/dist/ddv.css"
     ]
   }
   ```

3. Modify `angular.json` to raise the size limit of the initial bundle. With the SDK, the bundle is larger than the default limit of 1 MB, and `npm run build` fails.

   ```json
   {
     "budgets": [
       {
         "type": "initial",
         "maximumWarning": "5mb",
         "maximumError": "5mb"
       }
     ]
   }
   ```

> [!NOTE]
> The JavaScript of the SDK is bundled by Angular through the `import` statements below. The WASM engine resources are loaded from the jsDelivr CDN by default. If you want to serve the resources from your own server, please refer to [Hosting SDK Resources Yourself]({{ site.gettingstarted }}self_host_resources.html).
>
> The engine files must match the version of the installed package. Otherwise, the SDK reports error `-80053`. Before you deploy your app, replace `@latest` in `engineResourcePath` with the installed version, for example `@5.1.0`. When you upgrade the package, change this version too.

## Create a Document Viewer Component

1. Generate a viewer component.

   ```bash
   ng generate component components/viewer
   ```

2. Add the following HTML code to `src/app/components/viewer/viewer.html`.

   ```html
   <div id="container"></div>
   ```

3. Add the following CSS code to `src/app/components/viewer/viewer.css`.

   ```css
   :host, #container {
       width: 100%;
       height: 100%;
   }
   ```

4. Add the following code to `src/app/components/viewer/viewer.ts`. It will bind Edit Viewer to a container. A license is set here. You can apply for a 30-day trial on [this page](https://www.dynamsoft.com/customer/license/trialLicense?product=ddv&deploymenttype=browser).

   ```ts
   import { Component, OnDestroy, OnInit } from '@angular/core';
   import { DDV } from 'dynamsoft-document-viewer';
   import { AnnotationPlugin } from 'dynamsoft-document-viewer/annotation';
   import { FormPlugin } from 'dynamsoft-document-viewer/form';

   // The external CSS for an Angular project should be imported via the angular.json file.
   // import "dynamsoft-document-viewer/dist/ddv.css"

   @Component({
     selector: 'app-viewer',
     standalone: true,
     imports: [],
     templateUrl: './viewer.html',
     styleUrl: './viewer.css'
   })
   export class Viewer implements OnInit, OnDestroy {
     async ngOnInit() {
       DDV.on('error', (e) => {
         alert(e.message)
       })

       // Public trial license which is valid for 24 hours
       // You can request a 30-day trial key from https://www.dynamsoft.com/customer/license/trialLicense?product=ddv&deploymenttype=browser
       DDV.Core.license = 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9';
       DDV.Core.engineResourcePath = 'https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/engine';
       // Use DDV Plugin
       DDV.use(AnnotationPlugin);
       DDV.use(FormPlugin);
       // Preload DDV Resource
       await DDV.Core.init();

       new DDV.EditViewer({
         container: 'container'
       });
     }

     ngOnDestroy() {
       DDV.unload();
     }
   }
   ```

> [!NOTE]
> - The form plugin depends on the annotation plugin, so it must be installed after it. Both plugins must be installed before creating any viewer or document. See [Plugins and On-Demand Loading](/features/plugins-and-on-demand-loading.md) for more details.
> - Call `DDV.unload()` in `ngOnDestroy` to release all DDV resources when the component is destroyed.

## Use the Document Viewer Component

1. Replace the content of `src/app/app.html` with the following code to add the viewer component.

   ```html
   <h1>Hello World for Angular</h1>
   <app-viewer></app-viewer>
   <router-outlet></router-outlet>
   ```

2. Import the viewer component in `src/app/app.ts`.

   ```ts
   import { Component } from '@angular/core';
   import { CommonModule } from '@angular/common';
   import { RouterOutlet } from '@angular/router';
   import { Viewer } from './components/viewer/viewer';

   @Component({
     selector: 'app-root',
     standalone: true,
     templateUrl: './app.html',
     styleUrl: './app.css',
     imports: [
       CommonModule,
       RouterOutlet,
       Viewer,
     ],
   })
   export class App {
   }
   ```

3. Add CSS in `src/app/app.css`.

   ```css
   :host {
       width: 100%;
       height: 100%;
       display: flex;
       flex-direction: column;
   }
   ```

4. Add the following global CSS in `src/styles.css`.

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
   ```

Run the app with the following command and you should see the viewer mounted in your application!

```bash
npm run start
```

## Other Samples

You can find other samples on [this GitHub repo](https://github.com/Dynamsoft/document-viewer-samples/tree/main/hello-world).
