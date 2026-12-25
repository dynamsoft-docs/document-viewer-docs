---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Namespace - Dynamsoft.DDV
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Namespace, Dynamsoft.DDV
breadcrumbText: Dynamsoft.DDV
description: Dynamsoft Document Viewer Documentation API Reference Namespace Dynamsoft.DDV Page
permalink: /api/namespace/ddv.html
---

# Dynamsoft.DDV

## Index

**Handler Configuration**

| API Name                        | Description                                       |
| ------------------------------- | ------------------------------------------------- |
| [`<static> setProcessingHandler()`](#static-setprocessinghandler) | Set a processing handler to the DDV system.       |

**Members**

| API Name                        | Description                                       |
| ------------------------------- | ------------------------------------------------- |
| [`<static> documentManager`](#static-documentmanager)   | [`DocumentManager`]({{ site.api }}class/documentmanager.html) instance.   |
| [`<static> annotationManager`](#static-annotationmanager)   | [`AnnotationManager`]({{ site.api }}class/annotationmanager.html) instance. |
| [`<static> formManager`](#static-formmanager)   | [`FormManager`]({{ site.api }}class/formmanager.html) instance. It is `undefined` if the form plugin is not installed. |

**Classes**

- [DocumentManager]({{ site.api }}class/documentmanager.html)
- [AnnotationManager]({{ site.api }}class/annotationmanager.html)
- [FormManager]({{ site.api }}class/formmanager.html)
- [EditViewer]({{ site.api }}class/editviewer.html)
- [CaptureViewer]({{ site.api }}class/captureviewer.html)
- [PerspectiveViewer]({{ site.api }}class/perspectiveviewer.html)
- [BrowseViewer]({{ site.api }}class/browseviewer.html)

- Advanced
    - [ImageFilter]({{ site.api }}class/advanced/imagefilter.html)
    - [DocumentDetect]({{ site.api }}class/advanced/documentdetect.html)

**Methods**

| API Name                        | Description                                       |
| ------------------------------- | ------------------------------------------------- |
| [`<static> getDefaultUiConfig()`](#static-getdefaultuiconfig)   | Get default UiConfig object.                      |
| [`<static> addFonts()`](#static-addfonts)                  | Add font to library.             |
| [`<static> clearLastError()`](#static-clearlasterror)       | Clear the last error or warning.                  |
| [`<static> unload()`](#static-unload)               | Unload all DDV resources.                         |
| [`<static> use()`](#static-use)               | Load a plugin                         |


**Properties**

| API Name                        | Description                                       |
| ------------------------------- | ------------------------------------------------- |
| [`<static> lastError `](#static-lasterror)             | Return the last error or warning.                 |

**Events**

| API Name | Description                                        |
| -------- | -------------------------------------------------- |
| [`<static> on()`](#static-on)     | Bind a listener to the specified event.            |
| [`<static> off()`](#static-off)    | Unbind event listener(s) from the specified event. |

***Integrated Events***

| Event Name            | Description                          |
| --------------------- | ------------------------------------ |
| [`error`](#error)     | Triggered when any error occurs.     |
| [`warning`](#warning) | Triggered when any warning occurs.  |
| [`verbose`](#verbose) | Triggered when DDV is running.       |
| [`info`](#info)       | Triggered during various operations. |

## Handler Configuration

### `<static>` setProcessingHandler()

Set a processing handler to the DDV system.

**Syntax**

```typescript
static setProcessingHandler(handlerType: HandlerType, handler: any): void;
```

**Parameters**

`handlerType`: The type of processing handler. 

A `HandlerType` can be one of two types.

```typescript
type HandlerType = "documentBoundariesDetect"|"imageFilter";
```

`handler`: The handler to set. Please refer to [IDocumentDetect]({{ site.api }}interface/idocumentdetect.html) and [IImageFilter]({{ site.api }}interface/iimagefilter.html).

> [!WARNING]
> The `documentBoundariesDetect` handler type is deprecated.

**Exception**

 Error Code  | Error Message                                        
--------|-----------------------------------------------------
 -80100 | *XXX(API)*: *XXX(ParameterName)* is invalid.   
 -80102 | *XXX(API)*: *XXX(ParameterName)* is missing.  
 -80103 | *XXX(API)*: The value for *XXX(ParameterName)* is not supported.
 -80500 | The '<%param%>' plugin is not installed.  

**Remark**

- Please configure the handler before creating a viewer.
- If `documentBoundariesDetect` handler is not set, the default element `Dynamsoft.DDV.Elements.AutoDetect` will be disabled.
- If `imageFilter` handler is not set, the default element `Dynamsoft.DDV.Elements.Filter` will be disabled.
- [How to configure image filter]({{ site.features }}advanced/imagefilter.html)
- [How to configure boundaries detection]({{ site.features }}advanced/documentdetect.html)

## Member

### `<static>` documentManager

[`DocumentManager`]({{ site.api }}class/documentmanager.html) instance.

**Code Snippet**

```typescript
Dynamsoft.DDV.Core.license = "Your-License-String";
Dynamsoft.DDV.Core.engineResourcePath = "https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/engine"; // lead to a folder containing the distributed WASM files
await Dynamsoft.DDV.Core.init(); 

const docManager = Dynamsoft.DDV.documentManager;
```

### `<static>` annotationManager

[`AnnotationManager`]({{ site.api }}class/annotationmanager.html) instance. It is `undefined` if the annotation plugin is not installed.

**Syntax**

```typescript
annotationManager: AnnotationManager | undefined;
```

**Code Snippet**

```typescript
Dynamsoft.DDV.Core.license = "Your-License-String";
Dynamsoft.DDV.Core.engineResourcePath = "https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/engine"; // lead to a folder containing the distributed WASM files
await Dynamsoft.DDV.Core.init(); 

Dynamsoft.DDV.use(Dynamsoft.DDV.AnnotationPlugin);

const annotManager = Dynamsoft.DDV.annotationManager;
```

### `<static>` formManager

[`FormManager`]({{ site.api }}class/formmanager.html) instance. It is `undefined` if the form [plugin](/features/plugins-and-on-demand-loading.md) is not installed.

**Syntax**

```typescript
formManager: FormManager | undefined;
```

**Remark**

- The form plugin depends on the annotation plugin. Install `AnnotationPlugin` before `FormPlugin`.
- Install the plugins before creating any viewer or document.

**Code Snippet**

```typescript
Dynamsoft.DDV.Core.license = "Your-License-String";
Dynamsoft.DDV.Core.engineResourcePath = "https://cdn.jsdelivr.net/npm/dynamsoft-document-viewer@latest/dist/engine"; // lead to a folder containing the distributed WASM files
await Dynamsoft.DDV.Core.init(); 

Dynamsoft.DDV.use(Dynamsoft.DDV.AnnotationPlugin);
Dynamsoft.DDV.use(Dynamsoft.DDV.FormPlugin);

const formManager = Dynamsoft.DDV.formManager;
```


## Methods

| API Name                        | Description                                       |
| ------------------------------- | ------------------------------------------------- |
| [`<static> getDefaultUiConfig()`](#static-getdefaultuiconfig)   | Get default UiConfig object.                      |
| [`<static> clearLastError()`](#static-clearlasterror)       | Clear the last error or warning.                  |
| [`<static> unload()`](#static-unload)               | Unload all DDV resources.                         |

### `<static>` getDefaultUiConfig()

Get default UiConfig object.

**Syntax**

```typescript
static getDefaultUiConfig(viewerType: ViewerType): UiConfig | null;
```

**Parameters**

`viewerType`: A `ViewerType` can be one of four types.

```typescript
type ViewerType = "editViewer"|"captureViewer"|"perspectiveViewer"|"browseViewer";
```


**Return Values**

The [default UiConfig]({{ site.ui }}default_ui.html) object for each kind of viewer.

**Code Snippet**

```typescript
const defaultEditUi = Dynamsoft.DDV.getDefaultUiConfig("editViewer");
```

**Warning**

 Error Code  | Error Message                                                           | API Return Value
--------|------------------------------------------------------------------------|----------------------
 -80100 | *XXX(API)*: *XXX(ParameterName)* is invalid.                      | `null`
 -80102 | *XXX(API)*: *XXX(ParameterName)* is missing.                     | `null`
 -80103 | *XXX(API)*: The value for *XXX(ParameterName)* is not supported.| `null`
 -80501 | Some elements are ignored because the required plugin is not installed.| `UiConfig` 


### `<static>` addFonts()

Add font to library. You can fetch a font via an URL or use the [`queryLocalFonts()`](https://developer.mozilla.org/en-US/docs/Web/API/Window/queryLocalFonts) API to get the fonts installed on the local system.

**Syntax**

```typescript
addFonts(fonts: Blob[]): Promise<string[]>;
```

**Parameters**

`fonts`: Specify the fonts to add.

**Return Values**

Array of font names.

**Exception**

 Error Code | Error Message                                               
 ---------- | ------------------------------------------------------------ 
 -80100     | *XXX(API)*: *XXX(ParameterName)* is invalid.                
 -80102     | *XXX(API)*: *XXX(ParameterName)* is missing.                



### `<static>` clearLastError()

Clear the last error or warning.

**Syntax**

```typescript
static clearLastError(): void;
```

**Remark**

- Once called this method, [`lastError`](#static-lasterror) will return `undefined`.

### `<static>` unload()

Unload all DDV resources.

**Syntax**

```typescript
static unload(): void;
```


### `<static>` use()

Load a plugin. See [Plugins and On-Demand Loading](/features/plugins-and-on-demand-loading.md).

**Syntax**

```typescript
static use(plugin: DDVPlugin): boolean;
```

**Code Snippet**

```typescript
Dynamsoft.DDV.use(Dynamsoft.DDV.AnnotationPlugin);
Dynamsoft.DDV.use(Dynamsoft.DDV.CameraPlugin);
Dynamsoft.DDV.use(Dynamsoft.DDV.ImagePdfParserPlugin);
Dynamsoft.DDV.use(Dynamsoft.DDV.FormPlugin);
```

**Remark**

- Install the plugins before creating any viewer or document. Once a viewer or document exists, installing a new plugin fails.
- Calling `use()` with an already installed plugin is safe. It does not install the plugin again and is not restricted by the timing rule above.
- Some plugins depend on other plugins. For example, `FormPlugin` requires `AnnotationPlugin`, so `AnnotationPlugin` must be installed first.

**Exception**

 Error Code | Error Message                                               
 ---------- | ------------------------------------------------------------ 
 -80100     | *XXX(API)*: *XXX(ParameterName)* is invalid.                
 -80102     | *XXX(API)*: *XXX(ParameterName)* is missing.                
 -80502     | The '<%api%>' plugin must be installed before using the '<%param%>' plugin.
 -80503     | The '<%param%>' plugin cannot be installed after a viewer or document has been created.


## Properties

| API Name                        | Description                                       |
| ------------------------------- | ------------------------------------------------- |
| [`<static> lastError `](#static-lasterror)             | Return the last error or warning.                 |

### `<static>` lastError

Return the last error or warning.

**Syntax**

```typescript
static readonly lastError: DDVError;
```

**Return Values**

A [`DDVError`]({{ site.api }}interface/ddverror.html) object.

## Events

| API Name | Description                                        |
| -------- | -------------------------------------------------- |
| [`<static> on()`](#static-on)     | Bind a listener to the specified event.            |
| [`<static> off()`](#static-off)    | Unbind event listener(s) from the specified event. |

### `<static>` on()

Bind a listener to the specified event. 

**Syntax**

```typescript
static on(eventName: EventName, listener:(event:EventObject)=>void): void;
```

**Parameters**

`eventName`: Specify the event name. It should be [an integrated event name](#integrated-events).

`listener`: Specify the listener.

**Code Snippet**

```typescript
Dynamsoft.DDV.on("error", (e)=>{
    console.log(e.message, e.cause);
});
```

**Exception**

 Error Code  | Error Message                                        
--------|-----------------------------------------------------
 -80100 | *XXX(API)*: *XXX(ParameterName)* is invalid.   
 -80102 | *XXX(API)*: *XXX(ParameterName)* is missing.  
 -80103 | *XXX(API)*: The value for *XXX(ParameterName)* is not supported.

### `<static>` off()

Unbind event listener(s) from the specified event. 

**Syntax**

```typescript
static off(eventName: EventName, listener?:(event:EventObject)=>void): void;
```

**Parameters**

`eventName`: Specify the event name. It should be [an integrated event name](#integrated-events).

`listener`: Specify the listener. If no listener is specified, unbind all event listeners from the specified event.

**Code Snippet**

```typescript
Dynamsoft.DDV.off("error");
```

**Exception**

 Error Code  | Error Message                                        
--------|-----------------------------------------------------
 -80100 | *XXX(API)*: *XXX(ParameterName)* is invalid.   
 -80102 | *XXX(API)*: *XXX(ParameterName)* is missing.  
 -80103 | *XXX(API)*: The value for *XXX(ParameterName)* is not supported.

### Integrated Events

| Event Name            | Description                          |
| --------------------- | ------------------------------------ |
| [`error`](#error)     | Triggered when any error occurs.     |
| [`warning`](#warning) | Triggered when any warning occurs.   |
| [`verbose`](#verbose) | Triggered when DDV is running.       |
| [`info`](#info)       | Triggered during various operations. |

#### error

Triggered when any error occurs. 

**Callback**

An EventObject which contains the detailed error info.

**Attributes**

[`DDVError`]({{ site.api }}interface/ddverror.html): Detailed error info.

#### warning

Triggered when any warning occurs. 

**Callback**

An EventObject which contains the detailed warning info.

**Attributes**

[`DDVError`]({{ site.api }}interface/ddverror.html): Detailed warning info.

#### verbose

Triggered when DDV is running.

**Callback**

EventObject array which contains the detailed verbose info.

**Example**

```typescript
Dynamsoft.DDV.on("verbose", (...args) => { 
    console.log(...args); 
    if (args[0].cause) { 
        console.error(args[0].cause); 
    } 
});
```

#### info

Triggered for any of the following tasks:

- `init`
- `loadSource`
- `save`
- `filter`
- `perspective`
- `loadWasm`
- `printPreparation`

See [`InfoObject`]({{ site.api }}interface/infoobject.html) for details.

**Callback**

[`InfoObject`]({{ site.api }}interface/infoobject.html) which contains different attributes depending on the type of event.

**Example**

```js
Dynamsoft.DDV.on("info", (event) => {
    if(event.type === "loadSource" && event.status === "Pending"){
        console.log("Begin loading file")
    }
}) 
```