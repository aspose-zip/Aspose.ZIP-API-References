---
title: extraction_progressed event
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.z/zarchiveloadoptions/extraction_progressed/
---

<a id="member-extraction_progressed"></a>

## ZArchiveLoadOptions.extraction\_progressed event {#member-extraction_progressed-699c5923cfed0548dc25}

Gets or sets the delegate invoked when some bytes have been extracted.

```python
@property
def extraction_progressed(self) -> aspose.zip.Event[typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None]]:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`sender`|`typing.Any`| |
|`e`|[`aspose.zip.ProgressEventArgs`](/zip/python-net/aspose.zip/progresseventargs/)| |

### Remarks

Event sender is the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) instance which extraction is progressed.

## See Also

* module [aspose.zip.z](/zip/python-net/aspose.zip.z/)
* class [ZArchiveLoadOptions](/zip/python-net/aspose.zip.z/zarchiveloadoptions/)
* class [Event](/zip/python-net/aspose.zip/event/)

