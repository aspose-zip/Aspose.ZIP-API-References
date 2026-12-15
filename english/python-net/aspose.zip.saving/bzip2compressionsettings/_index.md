---
title: Bzip2CompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip.saving/bzip2compressionsettings/
---

## Bzip2CompressionSettings class

Settings for Bzip2 compression within a ZIP archive.

**Inheritance:** [aspose.zip.saving.CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/)

The Bzip2CompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-d825d980421c45c41a7d"></a>`Bzip2CompressionSettings() -> None`|Initializes a new instance of the [Bzip2CompressionSettings](/zip/python-net/aspose.zip.saving/bzip2compressionsettings/) class with default block size, equals to 9 hundred of kilobytes.|
|[`Bzip2CompressionSettings(block_size: int, /) -> None`](#member-__init__-60ca5f5dd6e3cd5f4136)|Initializes a new instance of the [Bzip2CompressionSettings](/zip/python-net/aspose.zip.saving/bzip2compressionsettings/) class.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-block_size"></a><a id="member-block_size-37c3b287ff803dcd9d07"></a>`block_size (read: int)`|Block size in hundreds of kilobytes.|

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

<a id="member-__init__"></a><a id="member-__init__-60ca5f5dd6e3cd5f4136"></a>

### `Bzip2CompressionSettings(block_size: int, /) -> None`

#### Parameters

`block_size` — Block size in hundreds of kilobytes.

#### Raises

`ValueError` — Block size is not between 1 and 9.

### Remarks

bzip2 compresses files using the Burrows-Wheeler block sorting text compression algorithm, and Huffman coding.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

