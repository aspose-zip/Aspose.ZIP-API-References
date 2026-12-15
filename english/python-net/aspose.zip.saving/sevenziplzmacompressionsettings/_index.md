---
title: SevenZipLZMACompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 220
url: /python-net/aspose.zip.saving/sevenziplzmacompressionsettings/
---

## SevenZipLZMACompressionSettings class

Settings for LZMA compression method within 7z archive.

**Inheritance:** [aspose.zip.saving.SevenZipCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipcompressionsettings/)

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-7c12c0a1198267214bf6"></a>[`SevenZipLZMACompressionSettings()`](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/__init__/#member-__init__-7c12c0a1198267214bf6)|Initializes a new instance of the [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/) class with default parameters.|
|<a id="member-__init__-5cd4aaaacbf9457baa05"></a>[`SevenZipLZMACompressionSettings(dictionary_size)`](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/__init__/#member-__init__-5cd4aaaacbf9457baa05)|Initializes a new instance of the [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/) class with specified dictionary size, number of fast bytes equal to 32, number of literal context bits equal to 3.|
|<a id="member-__init__-7e66196be028c0395004"></a>[`SevenZipLZMACompressionSettings(dictionary_size, number_of_fast_bytes, literal_context_bits)`](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/__init__/#member-__init__-7e66196be028c0395004)|Initializes a new instance of the [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/) class with specified dictionary size, number of fast bytes and number of literal context bits.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-dictionary_size"></a><a id="member-dictionary_size-8da13d7be478bf7bf635"></a>[`dictionary_size`](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/dictionary_size/)|Dictionary (history buffer) size indicates how many bytes of the recently processed uncompressed data is kept in memory. If not set, will be chosen accordingly to entry size. Must be between 4096 and 1073741824, or equal to zero for automatic detection based on entry size.|
|<a id="member-literal_context_bits"></a><a id="member-literal_context_bits-9a432b4bb2e0ba584a17"></a>[`literal_context_bits`](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/literal_context_bits/)|Gets the number of literal context bits.|
|<a id="member-method"></a><a id="member-method-ccb827bea0a801094a7b"></a>[`method`](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/method/)|Gets compression or decompression method.|
|<a id="member-number_of_fast_bytes"></a><a id="member-number_of_fast_bytes-ac90d696e36bd0ed4991"></a>[`number_of_fast_bytes`](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/number_of_fast_bytes/)|Gets the number of bytes used for fast match searching in the LZMA algorithm.|

### Remarks

The Lempel–Ziv–Markov chain algorithm (LZMA) is an algorithm used to perform lossless data compression. This algorithm uses a dictionary compression scheme somewhat similar to the LZ77 algorithm and features a high compression ratio and a variable compression-dictionary size.

 

See more: [Lempel–Ziv–Markov chain algorithm](https://en.wikipedia.org/wiki/Lempel–Ziv–Markov_chain_algorithm)

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

