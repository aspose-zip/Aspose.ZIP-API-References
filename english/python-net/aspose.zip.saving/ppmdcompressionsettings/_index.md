---
title: PPMdCompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip.saving/ppmdcompressionsettings/
---

## PPMdCompressionSettings class

Settings for PPMd compression within a ZIP archive.

**Inheritance:** [aspose.zip.saving.CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/)

The PPMdCompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`PPMdCompressionSettings() -> None`](#member-__init__-d0aa4ea45299a8612548)|Initializes a new instance of the [PPMdCompressionSettings](/zip/python-net/aspose.zip.saving/ppmdcompressionsettings/) class with default model order and sub-allocator size.|
|[`PPMdCompressionSettings(model_order: int, suballocator_size: int, /) -> None`](#member-__init__-6735dbf0dd326633ebcb)|Initializes a new instance of the [PPMdCompressionSettings](/zip/python-net/aspose.zip.saving/ppmdcompressionsettings/) class.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-model_order"></a><a id="member-model_order-3733505d6c9238f8b044"></a>`model_order (read: int)`|Gets the order of the model.|
|<a id="member-suballocator_size"></a><a id="member-suballocator_size-a26869509cda289633c0"></a>`suballocator_size (read: int)`|Gets the sub-allocator size in MB.|

## Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/)

### Properties
| Name | Description |
| :- | :- |
|[`static bzip2 (read: aspose.zip.saving.Bzip2CompressionSettings)`](/zip/python-net/aspose.zip.saving/compressionsettings/#member-bzip2-df0cefdbccfaef4bf182)|An instance of `Bzip2CompressionSettings` with default parameters.|
|[`static deflate (read: aspose.zip.saving.DeflateCompressionSettings)`](/zip/python-net/aspose.zip.saving/compressionsettings/#member-deflate-ab7f62b2094bdb03ea4b)|An instance of `DeflateCompressionSettings` with default parameters.|
|[`static enhanced_deflate (read: aspose.zip.saving.EnhancedDeflateCompressionSettings)`](/zip/python-net/aspose.zip.saving/compressionsettings/#member-enhanced_deflate-592d6c9af9c85bb5f4fc)|An instance of `EnhancedDeflateCompressionSettings` with default parameters.|
|[`static lzma (read: aspose.zip.saving.LzmaCompressionSettings)`](/zip/python-net/aspose.zip.saving/compressionsettings/#member-lzma-58f685f9c268f99d4e1f)|An instance of `LzmaCompressionSettings` with default parameters.|
|[`static pp_md (read: aspose.zip.saving.PPMdCompressionSettings)`](/zip/python-net/aspose.zip.saving/compressionsettings/#member-pp_md-b487f754af4858e4ff46)|An instance of `PPMdCompressionSettings` with default parameters.|
|[`static store (read: aspose.zip.saving.StoreCompressionSettings)`](/zip/python-net/aspose.zip.saving/compressionsettings/#member-store-915467ed077a67bb5c35)|An instance of `StoreCompressionSettings` with default parameters.|
|[`static xz (read: aspose.zip.saving.XzCompressionSettings)`](/zip/python-net/aspose.zip.saving/compressionsettings/#member-xz-5332304658e020889598)|An instance of `XzCompressionSettings` with default parameters.|
|[`static zstd (read: aspose.zip.saving.ZstandardCompressionSettings)`](/zip/python-net/aspose.zip.saving/compressionsettings/#member-zstd-d6217d525a529616acd9)|An instance of `ZstandardCompressionSettings` with default parameters.|

<a id="member-__init__"></a><a id="member-__init__-d0aa4ea45299a8612548"></a>

### `PPMdCompressionSettings() -> None`

#### Remarks

The default model order is 8, and the sub-allocator size is 50MB.

<a id="member-__init__-6735dbf0dd326633ebcb"></a>

### `PPMdCompressionSettings(model_order: int, suballocator_size: int, /) -> None`

#### Parameters

`model_order` — Order of the model.

`suballocator_size` — Memory size in MB suballocator may consume.

#### Raises

`ValueError` — `model_order` is not between 2 and 16. - or - `suballocator_size` is not between 1 and 256.

#### Remarks

Bigger model orders almost surely results in better compression and surely more memory and CPU usage.

 

The PPMd algorithm might need a lot of memory, especially when used on large files and/or used with large model order. If ppmd needs more memory than you give it, the compression will be worse.

### Remarks

PPMd is a data compression algorithm developed by Dmitry Shkarin. This algorithm is based on predictive phrase matching on multiple order contexts.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

