---
layout: default-layout
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
title: Dynamsoft Document Viewer API Reference - Interface IDocumentDetect
keywords: Documentation, Dynamsoft Document Viewer, API Reference, Interface IDocumentDetect
breadcrumbText: Interface IDocumentDetect
description: Dynamsoft Document Viewer Documentation API Reference Interface IDocumentDetect Page
permalink: /api/interface/idocumentdetect.html
---

# IDocumentDetect

It is implemented by [`DocumentDetect`]({{ site.api }}class/advanced/documentdetect.html) Class.

## Members

### detect()

**Syntax**

```typescript
detect(image: VImageData, config?: DocumentDetectConfig): Promise<DocumentDetectResult>;
```

**Parameters**

`image`: The image which is used to detect boundaries. Please refer to [`VImageData`]({{ site.api }}interface/vimagedata.html).

`config`: The configuration of document detect. Please refer to [`DocumentDetectConfig`]({{ site.api }}interface/documentdetectconfig.html).

**Return Value**

A promise resolving to a [`DocumentDetectResult`]({{ site.api }}interface/documentdetectresult.html) object that contains the detected result.

### getStatusMsg()

**Syntax**

```typescript
getStatusMsg(status: EnumDocumentDetectionStatus): string;
```

**Parameters**

`status`: The status during detection. Please refer to [`EnumDocumentDetectionStatus`]({{ site.api }}enumeration-type/enumdocumentdetectionstatus.html).

**Return Value**

The status message string.

### processDetectResult()

**Syntax**

```typescript
processDetectResult(detectResult: DetectResult): DocumentDetectResult;
```

**Parameters**

`detectResult`: The detected result. Please refer to [`DetectResult`]({{ site.api }}interface/detectresult.html).

**Return Value**

A [`DocumentDetectResult`]({{ site.api }}interface/documentdetectresult.html) object that contains the detected result.

### calculateConfidence()

**Syntax**

```typescript
calculateConfidence(location: Quad, width: number, height: number): DocumentDetectConfidence;
```

**Parameters**

`location`: The detected quadrilateral. Please refer to [`Quad`]({{ site.api }}enumeration-type/quad.html).

`width`: The width of the image.

`height`: The height of the image.

**Return Value**

An object with the properties `angleConfidence`, `areaConfidence`, and `centerConfidence`.

### calculateTotalConfidence()

**Syntax**

```typescript
calculateTotalConfidence(conf: DocumentDetectConfidence): number;
```

**Parameters**

`conf`: The object which `calculateConfidence()` returns.

**Return Value**

The total confidence.

### reset()

**Syntax**

```typescript
reset(): void;
```

### destroy()

**Syntax**

```typescript
destroy(): void;
```
