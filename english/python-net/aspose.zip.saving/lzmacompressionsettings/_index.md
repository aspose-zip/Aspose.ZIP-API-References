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

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-46e33c19946fd61ad257"></a>[`LzmaCompressionSettings()`](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/__init__/#member-__init__-46e33c19946fd61ad257)|Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with default parameters.|
|<a id="member-__init__-14567b71ad9abcf36858"></a>[`LzmaCompressionSettings(dictionary_size)`](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/__init__/#member-__init__-14567b71ad9abcf36858)|Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with specified dictionary size, default number of fast bytes equal to 32 and number of literal context bits equal to 3.|
|<a id="member-__init__-74f4c23e0568b7dd72c3"></a>[`LzmaCompressionSettings(dictionary_size, number_of_fast_bytes, literal_context_bits)`](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/__init__/#member-__init__-74f4c23e0568b7dd72c3)|Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with specified dictionary size, number of fast bytes and number of literal context bits.|
## Properties
| Name | Description |
| :- | :- |
|[`bzip2`](/zip/python-net/aspose.zip.saving/compressionsettings/bzip2/)|An instance of `Bzip2CompressionSettings` with default parameters. (Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/))|
|[`deflate`](/zip/python-net/aspose.zip.saving/compressionsettings/deflate/)|An instance of `DeflateCompressionSettings` with default parameters. (Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/))|
|<a id="member-dictionary_size"></a><a id="member-dictionary_size-735a8e618821ed0fc92f"></a>[`dictionary_size`](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/dictionary_size/)|Dictionary (history buffer) size indicates how many bytes of the recently processed uncompressed data are kept in memory.|
|[`enhanced_deflate`](/zip/python-net/aspose.zip.saving/compressionsettings/enhanced_deflate/)|An instance of `EnhancedDeflateCompressionSettings` with default parameters. (Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/))|
|<a id="member-literal_context_bits"></a><a id="member-literal_context_bits-9a432b4bb2e0ba584a17"></a>[`literal_context_bits`](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/literal_context_bits/)|Gets the number of literal context bits.|
|[`lzma`](/zip/python-net/aspose.zip.saving/compressionsettings/lzma/)|An instance of `LzmaCompressionSettings` with default parameters. (Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/))|
|<a id="member-number_of_fast_bytes"></a><a id="member-number_of_fast_bytes-ac90d696e36bd0ed4991"></a>[`number_of_fast_bytes`](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/number_of_fast_bytes/)|Gets the number of bytes used for fast match searching in the LZMA algorithm.|
|[`pp_md`](/zip/python-net/aspose.zip.saving/compressionsettings/pp_md/)|An instance of `PPMdCompressionSettings` with default parameters. (Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/))|
|[`store`](/zip/python-net/aspose.zip.saving/compressionsettings/store/)|An instance of `StoreCompressionSettings` with default parameters. (Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/))|
|[`xz`](/zip/python-net/aspose.zip.saving/compressionsettings/xz/)|An instance of `XzCompressionSettings` with default parameters. (Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/))|
|[`zstd`](/zip/python-net/aspose.zip.saving/compressionsettings/zstd/)|An instance of `ZstandardCompressionSettings` with default parameters. (Inherited from [CompressionSettings](/zip/python-net/aspose.zip.saving/compressionsettings/))|

### Remarks

The Lempel–Ziv–Markov chain algorithm (LZMA) is an algorithm used to perform lossless data compression. This algorithm uses a dictionary compression scheme somewhat similar to the LZ77 algorithm and features a high compression ratio and a variable compression-dictionary size.

 

See more: [Lempel–Ziv–Markov chain algorithm](https://en.wikipedia.org/wiki/Lempel–Ziv–Markov_chain_algorithm)

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

