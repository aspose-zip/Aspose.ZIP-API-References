---
title: open method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 60
url: /python-net/aspose.zip.apple/applearchiveentry/open/
---

<a id="member-open"></a>

## AppleArchiveEntry.open method {#member-open-4ef9083ee407a24c2366}

Opens the entry for extraction and provides a stream with the entry content.

```python
def open(self) -> typing.BinaryIO:
    ...
```

### Returns

A readable stream that contains the extracted entry data.

### Exceptions
| Exception | Description |
| :- | :- |
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|The entry belongs to a solid Apple Archive or uses an unsupported compression method.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The checksum or digest stored for the entry does not match the extracted data.|
|`RuntimeError`|The entry belongs to an archive prepared for composition, or the entry data cannot be opened from a non-seekable archive stream.|
|`RuntimeError`|The source stream has been disposed.|
|`OSError`|An I/O error occurs.|

### Remarks

Read from the returned stream to obtain the original entry content. If the archive contains checksum fields, the checksum is verified while the returned stream is read.

## See Also

* module [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* class [AppleArchiveEntry](/zip/python-net/aspose.zip.apple/applearchiveentry/)

