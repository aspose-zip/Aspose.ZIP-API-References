---
title: AppleLzmaCompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.apple/applelzmacompressionsettings/
---

## AppleLzmaCompressionSettings class

Settings for LZMA compression within an Apple Archive (.aar) file.

**Inheritance:** [aspose.zip.apple.AppleCompressionSettings](/zip/python-net/aspose.zip.apple/applecompressionsettings/)

The AppleLzmaCompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-0eb591d275c61d625c06"></a>`AppleLzmaCompressionSettings() -> None`|Initializes a new instance of the [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/) class with default parameters.|
|[`AppleLzmaCompressionSettings(block_size: int, dictionary_size: int = 8388608, /) -> None`](#member-__init__-5e52bd8fdb30e0f8b9e1)|Initializes a new instance of the [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/) class.|
|[`AppleLzmaCompressionSettings(block_size: int, dictionary_size: int, fast_bytes: int, /) -> None`](#member-__init__-f08478b5ded1ab66ac17)|Initializes a new instance of the [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/) class.|
### Properties
| Name | Description |
| :- | :- |
|[`block_size (read: int)`](#member-block_size-37c3b287ff803dcd9d07)|Gets the size of each data block before compression.|
|[`dictionary_size (read: int)`](#member-dictionary_size-735a8e618821ed0fc92f)|Gets the dictionary size used for compression.|
|[`fast_bytes (read: int)`](#member-fast_bytes-71ac890e2c0db08781f6)|Gets the number of fast bytes used for compression.|

## Inherited from [AppleCompressionSettings](/zip/python-net/aspose.zip.apple/applecompressionsettings/)

### Properties
| Name | Description |
| :- | :- |
|[`static lz4 (read: aspose.zip.apple.AppleLz4CompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-lz4-0e5ce1b00e7db87b3851)|An instance of [AppleLz4CompressionSettings](/zip/python-net/aspose.zip.apple/applelz4compressionsettings/) with default parameters.|
|[`static lzfse (read: aspose.zip.apple.AppleLzfseCompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-lzfse-a27abed7ee212cf26131)|An instance of [AppleLzfseCompressionSettings](/zip/python-net/aspose.zip.apple/applelzfsecompressionsettings/) with default parameters.|
|[`static lzma (read: aspose.zip.apple.AppleLzmaCompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-lzma-643abbd592c2904681ea)|An instance of [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/) with default parameters.|
|[`static store (read: aspose.zip.apple.AppleStoreCompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-store-b7c2a6d01eacc6509cb6)|An instance of [AppleStoreCompressionSettings](/zip/python-net/aspose.zip.apple/applestorecompressionsettings/) with default parameters.|
|[`static zlib (read: aspose.zip.apple.AppleZlibCompressionSettings)`](/zip/python-net/aspose.zip.apple/applecompressionsettings/#member-zlib-d76f7ac3eb69e8cf7b18)|An instance of [AppleZlibCompressionSettings](/zip/python-net/aspose.zip.apple/applezlibcompressionsettings/) with default parameters.|

<a id="member-__init__"></a><a id="member-__init__-5e52bd8fdb30e0f8b9e1"></a>

### `AppleLzmaCompressionSettings(block_size: int, dictionary_size: int = 8388608, /) -> None`

#### Parameters

`block_size` — The size of each data block before compression.

`dictionary_size` — The dictionary size used for compression.

#### Raises

`ValueError` — `block_size` or `dictionary_size` is out of range.

<a id="member-__init__-f08478b5ded1ab66ac17"></a>

### `AppleLzmaCompressionSettings(block_size: int, dictionary_size: int, fast_bytes: int, /) -> None`

#### Parameters

`block_size` — The size of each data block before compression.

`dictionary_size` — The dictionary size used for compression.

`fast_bytes` — The number of fast bytes used for compression.

#### Raises

`ValueError` — `block_size`, `dictionary_size`, or `fast_bytes` is out of range.

<a id="member-block_size"></a><a id="member-block_size-37c3b287ff803dcd9d07"></a>

### `block_size (read: int)`

#### Value

The default value is 4 MiB.

<a id="member-dictionary_size"></a><a id="member-dictionary_size-735a8e618821ed0fc92f"></a>

### `dictionary_size (read: int)`

#### Value

The default value is 8 MiB.

<a id="member-fast_bytes"></a><a id="member-fast_bytes-71ac890e2c0db08781f6"></a>

### `fast_bytes (read: int)`

#### Value

The default value is 32.

### See Also

* namespace [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* assembly [Aspose.Zip](/zip/python-net/)

