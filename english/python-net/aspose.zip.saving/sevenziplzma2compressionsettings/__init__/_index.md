---
title: SevenZipLZMA2CompressionSettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/sevenziplzma2compressionsettings/__init__/
---

<a id="member-__init__"></a>

## SevenZipLZMA2CompressionSettings(dictionary\_size) {#member-__init__-14011e741700aa45e381}

Instantiates settings for LZMA2 compression method within 7z archive.

```python
def __init__(self, dictionary_size: int = 16777216, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`dictionary_size`|`int`|The Size of history buffer, must be between 4096 and 1073741824.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`dictionary_size` is too big or too small.|

### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM.

## SevenZipLZMA2CompressionSettings(dictionary\_size, fast\_bytes) {#member-__init__-0c77e9b10353cd214c8c}

Instantiates settings for LZMA2 compression method within 7z archive.

```python
def __init__(self, dictionary_size: int, fast_bytes: int = 32, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`dictionary_size`|`int`|The size of history buffer, must be between 4096 and 1073741824.|
|`fast_bytes`|`int`|Controls the number of fast bytes used by the LZMA2 compressors. A larger number of fast bytes can provide a better compression ratio at the expense of compression speed.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`dictionary_size` is too big or too small, or `fast_bytes` is too big or too small.|

### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM.

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [SevenZipLZMA2CompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzma2compressionsettings/)

