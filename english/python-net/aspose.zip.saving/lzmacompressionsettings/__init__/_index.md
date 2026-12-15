---
title: LzmaCompressionSettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/lzmacompressionsettings/__init__/
---

<a id="member-__init__"></a>

## LzmaCompressionSettings() {#member-__init__-46e33c19946fd61ad257}

Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with default parameters.

```python
def __init__(self) -> None:
    ...
```

## LzmaCompressionSettings(dictionary\_size) {#member-__init__-14567b71ad9abcf36858}

Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with specified dictionary size, default number of fast bytes equal to 32 and number of literal context bits equal to 3.

```python
def __init__(self, dictionary_size: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`dictionary_size`|`int`|Dictionary (history buffer) size in bytes. Must be between 4096 and 1073741824.|

## LzmaCompressionSettings(dictionary\_size, number\_of\_fast\_bytes, literal\_context\_bits) {#member-__init__-74f4c23e0568b7dd72c3}

Initializes a new instance of the [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/) class with specified dictionary size, number of fast bytes and number of literal context bits.

```python
def __init__(self, dictionary_size: int, number_of_fast_bytes: int, literal_context_bits: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`dictionary_size`|`int`|Dictionary (history buffer) size in bytes. Must be between 4096 and 1073741824.|
|`number_of_fast_bytes`|`int`|The number of bytes used for fast match searching in the LZMA algorithm. Can be in the range from 5 to 273.|
|`literal_context_bits`|`int`|Sets the number of literal context bits (high bits of previous literal). It can be in range from 0 to 8.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Thrown when either of arguments is outside the allowable range of values.|

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/)

