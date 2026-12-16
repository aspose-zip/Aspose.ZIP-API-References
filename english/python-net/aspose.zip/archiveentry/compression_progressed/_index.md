---
title: compression_progressed event
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 130
url: /python-net/aspose.zip/archiveentry/compression_progressed/
---

<a id="member-compression_progressed"></a>

## ArchiveEntry.compression\_progressed event {#member-compression_progressed-5d47e225cff8138f8470}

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

Event sender is an [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/)
* class [Event](/zip/python-net/aspose.zip/event/)

