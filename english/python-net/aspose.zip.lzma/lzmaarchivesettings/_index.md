---
title: LzmaArchiveSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.lzma/lzmaarchivesettings/
---

## LzmaArchiveSettings class

Settings for lzma archive.

The LzmaArchiveSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-97567fc2f3790ff48025"></a>`LzmaArchiveSettings() -> None`|Initializes a new instance of the [LzmaArchiveSettings](/zip/python-net/aspose.zip.lzma/lzmaarchivesettings/) class with default dictionary size, equals to 16 megabytes, number of fast bytes equal to 32 and literal context bits equal to 3.|
### Properties
| Name | Description |
| :- | :- |
|[`dictionary_size (read: int; write: int)`](#member-dictionary_size-8da13d7be478bf7bf635)|Dictionary (history buffer) size indicates how many bytes of the recently processed uncompressed data are kept in memory. If not set, will be chosen accordingly to entry size.|
|[`literal_context_bits (read: int; write: int)`](#member-literal_context_bits-9f8795fce3fc36d49f7e)|Gets or sets the number of literal context bits.|
|[`number_of_fast_bytes (read: int; write: int)`](#member-number_of_fast_bytes-f272b05d2186325e77a5)|Gets or sets the number of bytes used for fast match searching in the LZMA algorithm.|
### Events
| Name | Description |
| :- | :- |
|<a id="member-compression_progressed"></a><a id="member-compression_progressed-5d47e225cff8138f8470"></a>`compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None` ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream compressed.|

<a id="member-dictionary_size"></a><a id="member-dictionary_size-8da13d7be478bf7bf635"></a>

### `dictionary_size (read: int; write: int)`

#### Raises

`ValueError` — The value is too small ot too big.

`ValueError` — The value is not a power of two or three times a power of two.

#### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM. 

The disctionary size of LZMA archive must be either a power of two (2^n) or three times a power of two (3\*2^n).

<a id="member-literal_context_bits"></a><a id="member-literal_context_bits-9f8795fce3fc36d49f7e"></a>

### `literal_context_bits (read: int; write: int)`

#### Remarks

Literal Context Bits define how many of the most significant bits of the previous uncompressed byte are used to predict the bits of the next literal byte. Must be from 0 to 8.

<a id="member-number_of_fast_bytes"></a><a id="member-number_of_fast_bytes-f272b05d2186325e77a5"></a>

### `number_of_fast_bytes (read: int; write: int)`

#### Remarks

A higher value allows the compressor to search longer matches, which can improve the compression ratio slightly but slows down compression.

### Remarks

The Lempel–Ziv–Markov chain algorithm (LZMA) is an algorithm used to perform lossless data compression. This algorithm uses a dictionary compression scheme somewhat similar to the LZ77 algorithm and features a high compression ratio and a variable compression-dictionary size.

 

See more: [Lempel–Ziv–Markov chain algorithm](https://en.wikipedia.org/wiki/Lempel–Ziv–Markov_chain_algorithm)

### See Also

* namespace [aspose.zip.lzma](/zip/python-net/aspose.zip.lzma/)
* assembly [Aspose.Zip](/zip/python-net/)

