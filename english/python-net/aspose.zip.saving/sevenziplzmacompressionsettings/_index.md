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

The SevenZipLZMACompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-7c12c0a1198267214bf6"></a>`SevenZipLZMACompressionSettings() -> None`|Initializes a new instance of the [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/) class with default parameters.|
|[`SevenZipLZMACompressionSettings(dictionary_size: int, /) -> None`](#member-__init__-5cd4aaaacbf9457baa05)|Initializes a new instance of the [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/) class with specified dictionary size, number of fast bytes equal to 32, number of literal context bits equal to 3.|
|[`SevenZipLZMACompressionSettings(dictionary_size: int, number_of_fast_bytes: int, literal_context_bits: int, /) -> None`](#member-__init__-7e66196be028c0395004)|Initializes a new instance of the [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/) class with specified dictionary size, number of fast bytes and number of literal context bits.|
### Properties
| Name | Description |
| :- | :- |
|[`dictionary_size (read: int; write: int)`](#member-dictionary_size-8da13d7be478bf7bf635)|Dictionary (history buffer) size indicates how many bytes of the recently processed uncompressed data is kept in memory. If not set, will be chosen accordingly to entry size. Must be between 4096 and 1073741824, or equal to zero for automatic detection based on entry size.|
|[`literal_context_bits (read: int)`](#member-literal_context_bits-9a432b4bb2e0ba584a17)|Gets the number of literal context bits.|
|<a id="member-method"></a><a id="member-method-ccb827bea0a801094a7b"></a>`method (read: aspose.zip.saving.SevenZipCompressionMethod)`|Gets compression or decompression method.|
|[`number_of_fast_bytes (read: int)`](#member-number_of_fast_bytes-ac90d696e36bd0ed4991)|Gets the number of bytes used for fast match searching in the LZMA algorithm.|

<a id="member-__init__"></a><a id="member-__init__-5cd4aaaacbf9457baa05"></a>

### `SevenZipLZMACompressionSettings(dictionary_size: int, /) -> None`

#### Parameters

`dictionary_size` — Dictionary (history buffer) size in bytes. Must be between 4096 and 1073741824, or equal to zero for automatic detection based on entry size.

<a id="member-__init__-7e66196be028c0395004"></a>

### `SevenZipLZMACompressionSettings(dictionary_size: int, number_of_fast_bytes: int, literal_context_bits: int, /) -> None`

#### Parameters

`dictionary_size` — Dictionary (history buffer) size in bytes. Must be between 4096 and 1073741824, or equal to zero for automatic detection based on entry size.

`number_of_fast_bytes` — The number of bytes used for fast match searching in the LZMA algorithm. Can be in the range from 5 to 273.

`literal_context_bits` — Sets the number of literal context bits (high bits of previous literal). It can be in range from 0 to 8.

#### Raises

`ValueError` — Thrown when either of arguments is outside the allowable range of values.

<a id="member-dictionary_size"></a><a id="member-dictionary_size-8da13d7be478bf7bf635"></a>

### `dictionary_size (read: int; write: int)`

#### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM.

<a id="member-literal_context_bits"></a><a id="member-literal_context_bits-9a432b4bb2e0ba584a17"></a>

### `literal_context_bits (read: int)`

#### Remarks

Literal Context Bits define how many of the most significant bits of the previous uncompressed byte are used to predict the bits of the next literal byte. Must be from 0 to 8.

<a id="member-number_of_fast_bytes"></a><a id="member-number_of_fast_bytes-ac90d696e36bd0ed4991"></a>

### `number_of_fast_bytes (read: int)`

#### Remarks

A higher value allows the compressor to search longer matches, which can improve the compression ratio slightly but slows down compression.

### Remarks

The Lempel–Ziv–Markov chain algorithm (LZMA) is an algorithm used to perform lossless data compression. This algorithm uses a dictionary compression scheme somewhat similar to the LZ77 algorithm and features a high compression ratio and a variable compression-dictionary size.

 

See more: [Lempel–Ziv–Markov chain algorithm](https://en.wikipedia.org/wiki/Lempel–Ziv–Markov_chain_algorithm)

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

