---
title: compression_threads property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.lzip/lziparchivesettings/compression_threads/
---

<a id="member-compression_threads"></a>

## LzipArchiveSettings.compression\_threads property {#member-compression_threads-b97448cdc75e8ca6c369}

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
|`ValueError`|The number of threads is more than 100.|

### Remarks

Do not set this number more than CPU cores.

## See Also

* module [aspose.zip.lzip](/zip/python-net/aspose.zip.lzip/)
* class [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/)

