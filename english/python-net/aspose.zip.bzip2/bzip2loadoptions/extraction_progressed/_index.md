---
title: extraction_progressed event
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.bzip2/bzip2loadoptions/extraction_progressed/
---

<a id="member-extraction_progressed"></a>

## Bzip2LoadOptions.extraction\_progressed event {#member-extraction_progressed-699c5923cfed0548dc25}

Event raised invoked when some bytes have been extracted.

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

Event sender is the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) instance which extraction is progressed. The [aspose.zip.ProgressEventArgs.proceeded\_bytes](/zip/python-net/aspose.zip/progresseventargs/proceeded_bytes/#member-proceeded_bytes-6c6f4c14ed5f96a08863) is the number of bytes after extraction.

## See Also

* module [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* class [Bzip2LoadOptions](/zip/python-net/aspose.zip.bzip2/bzip2loadoptions/)
* class [Event](/zip/python-net/aspose.zip/event/)

