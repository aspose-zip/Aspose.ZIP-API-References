---
title: compression_progressed event
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.sevenzip/sevenziparchiveentry/compression_progressed/
---

<a id="member-compression_progressed"></a>

## SevenZipArchiveEntry.compression\_progressed event {#member-compression_progressed-5d47e225cff8138f8470}

Raises when a portion of raw stream compressed.

```python
@property
def compression_progressed(self) -> aspose.zip.Event[typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None]]:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`sender`|`typing.Any`| |
|`e`|[`aspose.zip.ProgressEventArgs`](/zip/python-net/aspose.zip/progresseventargs/)| |

### Remarks

Event sender is an [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) instance.

 

Does not invoke in solid mode and in multithreaded mode for LZMA2 entries.

## See Also

* module [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* class [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/)
* class [Event](/zip/python-net/aspose.zip/event/)

