---
title: AppleLz4CompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 60
url: /python-net/aspose.zip.apple/applelz4compressionsettings/
---

## AppleLz4CompressionSettings class

Settings for LZ4 compression within an Apple Archive (.aar) file.

**Inheritance:** [aspose.zip.apple.AppleCompressionSettings](/zip/python-net/aspose.zip.apple/applecompressionsettings/)

The AppleLz4CompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-c5b06f9a43c33f7e8671"></a>`AppleLz4CompressionSettings() -> None`|Initializes a new instance of the [AppleLz4CompressionSettings](/zip/python-net/aspose.zip.apple/applelz4compressionsettings/) class with default parameters.|
|[`AppleLz4CompressionSettings(block_size: int, /) -> None`](#member-__init__-6bbfea8bc36b92b8e35e)|Initializes a new instance of the [AppleLz4CompressionSettings](/zip/python-net/aspose.zip.apple/applelz4compressionsettings/) class.|
### Properties
| Name | Description |
| :- | :- |
|[`block_size (read: int)`](#member-block_size-37c3b287ff803dcd9d07)|Gets the size of each compressed `pbz4`/`bv41` block.|

## Inherited from [AppleCompressionSettings](/zip/python-net/aspose.zip.apple/applecompressionsettings/)

### Properties
| Name | Description |
| :- | :- |
|[`static lz4 (read: aspose.zip.apple.AppleLz4CompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-lz4-0e5ce1b00e7db87b3851)|An instance of [AppleLz4CompressionSettings](/zip/python-net/aspose.zip.apple/applelz4compressionsettings/) with default parameters.|
|[`static lzfse (read: aspose.zip.apple.AppleLzfseCompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-lzfse-a27abed7ee212cf26131)|An instance of [AppleLzfseCompressionSettings](/zip/python-net/aspose.zip.apple/applelzfsecompressionsettings/) with default parameters.|
|[`static lzma (read: aspose.zip.apple.AppleLzmaCompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-lzma-643abbd592c2904681ea)|An instance of [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/) with default parameters.|
|[`static store (read: aspose.zip.apple.AppleStoreCompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-store-b7c2a6d01eacc6509cb6)|An instance of [AppleStoreCompressionSettings](/zip/python-net/aspose.zip.apple/applestorecompressionsettings/) with default parameters.|
|[`static zlib (read: aspose.zip.apple.AppleZlibCompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-zlib-d76f7ac3eb69e8cf7b18)|An instance of [AppleZlibCompressionSettings](/zip/python-net/aspose.zip.apple/applezlibcompressionsettings/) with default parameters.|

<a id="member-__init__"></a><a id="member-__init__-6bbfea8bc36b92b8e35e"></a>

### `AppleLz4CompressionSettings(block_size: int, /) -> None`

#### Parameters

`block_size` — The size of each compressed `pbz4`/`bv41` block.

#### Raises

`ValueError` — `block_size` is not positive.

<a id="member-block_size"></a><a id="member-block_size-37c3b287ff803dcd9d07"></a>

### `block_size (read: int)`

#### Value

The default value is 4 MiB.

### See Also

* namespace [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* assembly [Aspose.Zip](/zip/python-net/)

