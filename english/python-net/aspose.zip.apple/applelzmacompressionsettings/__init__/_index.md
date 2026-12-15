---
title: AppleLzmaCompressionSettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.apple/applelzmacompressionsettings/__init__/
---

<a id="member-__init__"></a>

## AppleLzmaCompressionSettings() {#member-__init__-0eb591d275c61d625c06}

Initializes a new instance of the [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/) class with default parameters.

```python
def __init__(self) -> None:
    ...
```

## AppleLzmaCompressionSettings(block\_size, dictionary\_size) {#member-__init__-5e52bd8fdb30e0f8b9e1}

Initializes a new instance of the [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/) class.

```python
def __init__(self, block_size: int, dictionary_size: int = 8388608, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`block_size`|`int`|The size of each data block before compression.|
|`dictionary_size`|`int`|The dictionary size used for compression.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`block_size` or `dictionary_size` is out of range.|

## AppleLzmaCompressionSettings(block\_size, dictionary\_size, fast\_bytes) {#member-__init__-f08478b5ded1ab66ac17}

Initializes a new instance of the [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/) class.

```python
def __init__(self, block_size: int, dictionary_size: int, fast_bytes: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`block_size`|`int`|The size of each data block before compression.|
|`dictionary_size`|`int`|The dictionary size used for compression.|
|`fast_bytes`|`int`|The number of fast bytes used for compression.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`block_size`, `dictionary_size`, or `fast_bytes` is out of range.|

## See Also

* module [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* class [AppleLzmaCompressionSettings](/zip/python-net/aspose.zip.apple/applelzmacompressionsettings/)

