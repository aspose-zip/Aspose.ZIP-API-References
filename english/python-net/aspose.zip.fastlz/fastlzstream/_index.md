---
title: FastLZStream
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.fastlz/fastlzstream/
---

## FastLZStream class

A stream wrapper that compresses data with FastLZ. Implements decorator pattern.

The FastLZStream type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`FastLZStream(stream: typing.BinaryIO, compression_level: int) -> None`](#member-__init__-3366a816221006908f80)|Initializes a new instance of the [FastLZStream](/zip/python-net/aspose.zip.fastlz/fastlzstream/) class prepared for compression.|

<a id="member-__init__"></a><a id="member-__init__-3366a816221006908f80"></a>

### `FastLZStream(stream: typing.BinaryIO, compression_level: int) -> None`

#### Parameters

`stream` — The stream for saving compressed data.

`compression_level` — Use 1 for faster compression, use 2 for a better compression ratio.

#### Raises

`ValueError` — `stream` is null.

`ValueError` — `stream` does not support writing.

`ValueError` — `compression_level` is more than 2 or less than 1.

### See Also

* namespace [aspose.zip.fastlz](/zip/python-net/aspose.zip.fastlz/)
* assembly [Aspose.Zip](/zip/python-net/)

