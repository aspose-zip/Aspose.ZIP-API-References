---
title: SevenZipBZip2CompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 170
url: /python-net/aspose.zip.saving/sevenzipbzip2compressionsettings/
---

## SevenZipBZip2CompressionSettings class

Settings for BZip2 compression method within 7z archive.

**Inheritance:** [aspose.zip.saving.SevenZipCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipcompressionsettings/)

The SevenZipBZip2CompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-db23b2e3be09882a1016"></a>`SevenZipBZip2CompressionSettings() -> None`|Initializes a new instance of the [SevenZipBZip2CompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipbzip2compressionsettings/) class with default block size, equals to 9 hundred of kilobytes.|
|[`SevenZipBZip2CompressionSettings(block_size: int, /) -> None`](#member-__init__-c7baa2cdd3c5ca6481fd)|Initializes a new instance of the [SevenZipBZip2CompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipbzip2compressionsettings/) class.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-block_size"></a><a id="member-block_size-37c3b287ff803dcd9d07"></a>`block_size (read: int)`|Block size in hundreds of kilobytes.|
|<a id="member-method"></a><a id="member-method-ccb827bea0a801094a7b"></a>`method (read: aspose.zip.saving.SevenZipCompressionMethod)`|Gets compression or decompression method.|

<a id="member-__init__"></a><a id="member-__init__-c7baa2cdd3c5ca6481fd"></a>

### `SevenZipBZip2CompressionSettings(block_size: int, /) -> None`

#### Parameters

`block_size` — Block size in hundreds of kilobytes.

#### Raises

`ValueError` — `block_size` is too big or too small.

### Remarks

Bzip2 compresses files using the Burrows-Wheeler block sorting text compression algorithm, and Huffman coding.

 

See more: https://en.wikipedia.org/wiki/Bzip2

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

