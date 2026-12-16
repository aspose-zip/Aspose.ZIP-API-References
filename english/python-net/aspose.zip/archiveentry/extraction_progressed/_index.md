---
title: extraction_progressed event
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 140
url: /python-net/aspose.zip/archiveentry/extraction_progressed/
---

<a id="member-extraction_progressed"></a>

## ArchiveEntry.extraction\_progressed event {#member-extraction_progressed-72c4ec19e1f1a18e6e43}

Raises when a portion of raw stream extracted.

```python
@property
def extraction_progressed(self) -> aspose.zip.Event[typing.Callable[[typing.Any, aspose.zip.ProgressCancelEventArgs], None]]:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`sender`|`typing.Any`| |
|`e`|[`aspose.zip.ProgressCancelEventArgs`](/zip/python-net/aspose.zip/progresscanceleventargs/)| |

### Remarks

Event sender is an [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance. It is possible to cancel extraction.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/)
* class [Event](/zip/python-net/aspose.zip/event/)

