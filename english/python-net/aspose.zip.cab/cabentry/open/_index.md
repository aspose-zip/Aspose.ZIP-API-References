---
title: open method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 60
url: /python-net/aspose.zip.cab/cabentry/open/
---

<a id="member-open"></a>

## CabEntry.open method {#member-open-4ef9083ee407a24c2366}

Opens the entry for extraction and provides a stream with entry content.

```python
def open(self) -> typing.BinaryIO:
    ...
```

### Returns

The stream that represents the contents of the entry.

### Exceptions
| Exception | Description |
| :- | :- |
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|Stream initialization failed due to wrong data.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The archive is corrupted.|
|`RuntimeError`|The entry belongs to an archive prepared for composition.|
|`RuntimeError`|Thrown if the source has been disposed.|
|`OSError`|An I/O error occurs.|

### Remarks

Read from the stream to get the original content of a file. See examples section.

## See Also

* module [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* class [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/)

