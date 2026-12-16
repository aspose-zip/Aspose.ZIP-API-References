---
title: extraction_progressed event
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.zstandard/zstandardloadoptions/extraction_progressed/
---

<a id="member-extraction_progressed"></a>

## ZstandardLoadOptions.extraction\_progressed event {#member-extraction_progressed-699c5923cfed0548dc25}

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

Event sender is the [ZstandardArchive](/zip/python-net/aspose.zip.zstandard/zstandardarchive/) instance which extraction is progressed.

## See Also

* module [aspose.zip.zstandard](/zip/python-net/aspose.zip.zstandard/)
* class [ZstandardLoadOptions](/zip/python-net/aspose.zip.zstandard/zstandardloadoptions/)
* class [Event](/zip/python-net/aspose.zip/event/)

