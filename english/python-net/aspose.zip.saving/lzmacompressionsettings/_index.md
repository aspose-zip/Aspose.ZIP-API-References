---
title: LzmaCompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.saving/lzmacompressionsettings/
---

## LzmaCompressionSettings class

Settings for LZMA compression within a ZIP archive.

**Inheritance:** [aspose.zip.saving.CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/)

The LzmaCompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-46e33c19946fd61ad257"></a>`LzmaCompressionSettings() -> None`|Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with default parameters.|
|<a id="member-__init__-14567b71ad9abcf36858"></a>`LzmaCompressionSettings(dictionary_size: int, /) -> None`|Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with specified dictionary size, default number of fast bytes equal to 32 and number of literal context bits equal to 3.|
|<a id="member-__init__-74f4c23e0568b7dd72c3"></a>`LzmaCompressionSettings(dictionary_size: int, number_of_fast_bytes: int, literal_context_bits: int, /) -> None`|Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with specified dictionary size, number of fast bytes and number of literal context bits.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-dictionary_size"></a><a id="member-dictionary_size-735a8e618821ed0fc92f"></a>`dictionary_size (read: int)`|Dictionary (history buffer) size indicates how many bytes of the recently processed uncompressed data are kept in memory.|
|<a id="member-literal_context_bits"></a><a id="member-literal_context_bits-9a432b4bb2e0ba584a17"></a>`literal_context_bits (read: int)`|Gets the number of literal context bits.|
|<a id="member-number_of_fast_bytes"></a><a id="member-number_of_fast_bytes-ac90d696e36bd0ed4991"></a>`number_of_fast_bytes (read: int)`|Gets the number of bytes used for fast match searching in the LZMA algorithm.|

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

### Remarks

The Lempel–Ziv–Markov chain algorithm (LZMA) is an algorithm used to perform lossless data compression. This algorithm uses a dictionary compression scheme somewhat similar to the LZ77 algorithm and features a high compression ratio and a variable compression-dictionary size.

 

See more: [Lempel–Ziv–Markov chain algorithm](https://en.wikipedia.org/wiki/Lempel–Ziv–Markov_chain_algorithm)

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

