---
title: compression_threads property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.bzip2/bzip2saveoptions/compression_threads/
---

<a id="member-compression_threads"></a>

## Bzip2SaveOptions.compression\_threads property {#member-compression_threads-b97448cdc75e8ca6c369}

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
|`ValueError`|The number of threads is more than 100 or less than 1.|

## See Also

* module [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* class [Bzip2SaveOptions](/zip/python-net/aspose.zip.bzip2/bzip2saveoptions/)

