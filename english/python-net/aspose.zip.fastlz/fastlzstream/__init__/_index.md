---
title: FastLZStream constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.fastlz/fastlzstream/__init__/
---

<a id="member-__init__"></a>

## FastLZStream(stream, compression\_level) {#member-__init__-3366a816221006908f80}

Initializes a new instance of the [FastLZStream](/zip/python-net/aspose.zip.fastlz/fastlzstream/) class prepared for compression.

```python
def __init__(self, stream: typing.BinaryIO, compression_level: int) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The stream for saving compressed data.|
|`compression_level`|`int`|Use 1 for faster compression, use 2 for a better compression ratio.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`stream` is `None`.|
|`ValueError`|`stream` does not support writing.|
|`ValueError`|`compression_level` is more than 2 or less than 1.|

## See Also

* module [aspose.zip.fastlz](/zip/python-net/aspose.zip.fastlz/)
* class [FastLZStream](/zip/python-net/aspose.zip.fastlz/fastlzstream/)

