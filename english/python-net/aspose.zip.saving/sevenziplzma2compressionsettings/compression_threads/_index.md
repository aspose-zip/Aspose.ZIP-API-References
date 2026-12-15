---
title: compression_threads property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.saving/sevenziplzma2compressionsettings/compression_threads/
---

<a id="member-compression_threads"></a>

## SevenZipLZMA2CompressionSettings.compression\_threads property {#member-compression_threads-b97448cdc75e8ca6c369}

Gets or sets compression thread count. If the value is greater than 1, multithreading compression will be used.

```python
@property
def compression_threads(self) -> int:
    ...

@compression_threads.setter
def compression_threads(self, value: int) -> None:
    ...
```

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|The number of threads is higher than 32.|

### Remarks

Do not set this number more than CPU cores.

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [SevenZipLZMA2CompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzma2compressionsettings/)

