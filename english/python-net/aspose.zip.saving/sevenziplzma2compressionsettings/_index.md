---
title: SevenZipLZMA2CompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 210
url: /python-net/aspose.zip.saving/sevenziplzma2compressionsettings/
---

## SevenZipLZMA2CompressionSettings class

Settings for LZMA2 compression method within 7z archive.

**Inheritance:** [aspose.zip.saving.SevenZipCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipcompressionsettings/)

The SevenZipLZMA2CompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`SevenZipLZMA2CompressionSettings(dictionary_size: int = 16777216, /) -> None`](#member-__init__-14011e741700aa45e381)|Instantiates settings for LZMA2 compression method within 7z archive.|
|[`SevenZipLZMA2CompressionSettings(dictionary_size: int, fast_bytes: int = 32, /) -> None`](#member-__init__-0c77e9b10353cd214c8c)|Instantiates settings for LZMA2 compression method within 7z archive.|
### Properties
| Name | Description |
| :- | :- |
|[`compression_threads (read: int; write: int)`](#member-compression_threads-b97448cdc75e8ca6c369)|Gets or sets compression thread count. If the value is greater than 1, multithreading compression will be used.|
|[`dictionary_size (read: int)`](#member-dictionary_size-735a8e618821ed0fc92f)|Dictionary (history buffer) size indicates how many bytes of the recently processed uncompressed data are kept in memory.|
|<a id="member-fast_bytes"></a><a id="member-fast_bytes-71ac890e2c0db08781f6"></a>`fast_bytes (read: int)`|Gets the control number of fast bytes used by the LZMA2 compressor.|
|<a id="member-method"></a><a id="member-method-ccb827bea0a801094a7b"></a>`method (read: aspose.zip.saving.SevenZipCompressionMethod)`|Gets compression or decompression method.|

<a id="member-__init__"></a><a id="member-__init__-14011e741700aa45e381"></a>

### `SevenZipLZMA2CompressionSettings(dictionary_size: int = 16777216, /) -> None`

#### Parameters

`dictionary_size` — The Size of history buffer, must be between 4096 and 1073741824.

#### Raises

`ValueError` — `dictionary_size` is too big or too small.

#### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM.

<a id="member-__init__-0c77e9b10353cd214c8c"></a>

### `SevenZipLZMA2CompressionSettings(dictionary_size: int, fast_bytes: int = 32, /) -> None`

#### Parameters

`dictionary_size` — The size of history buffer, must be between 4096 and 1073741824.

`fast_bytes` — Controls the number of fast bytes used by the LZMA2 compressors. A larger number of fast bytes can provide a better compression ratio at the expense of compression speed.

#### Raises

`ValueError` — `dictionary_size` is too big or too small, or `fast_bytes` is too big or too small.

#### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM.

<a id="member-compression_threads"></a><a id="member-compression_threads-b97448cdc75e8ca6c369"></a>

### `compression_threads (read: int; write: int)`

#### Raises

`ValueError` — The number of threads is higher than 32.

#### Remarks

Do not set this number more than CPU cores.

<a id="member-dictionary_size"></a><a id="member-dictionary_size-735a8e618821ed0fc92f"></a>

### `dictionary_size (read: int)`

#### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM.

### Remarks

LZMA2 supports multiple runs of compressed LZMA data and uncompressed data.

 

See more: [Lempel–Ziv–Markov chain algorithm](https://en.wikipedia.org/wiki/Lempel–Ziv–Markov_chain_algorithm)

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

