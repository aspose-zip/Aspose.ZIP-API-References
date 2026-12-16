---
title: compression_progressed event
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip.bzip2/bzip2saveoptions/compression_progressed/
---

<a id="member-compression_progressed"></a>

## Bzip2SaveOptions.compression\_progressed event {#member-compression_progressed-5d47e225cff8138f8470}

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

This event won't be raised when compressing in multithreaded mode.

## See Also

* module [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* class [Bzip2SaveOptions](/zip/python-net/aspose.zip.bzip2/bzip2saveoptions/)
* class [Event](/zip/python-net/aspose.zip/event/)

