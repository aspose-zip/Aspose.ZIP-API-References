---
title: open method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.lz4/lz4archive/open/
---

<a id="member-open"></a>

## Lz4Archive.open method {#member-open-4ef9083ee407a24c2366}

Opens the archive for extraction and provides a stream with archive content.

```python
def open(self) -> typing.BinaryIO:
    ...
```

### Returns

The stream that represents the contents of the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Source stream is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong bytes found while initialize decoding.|
|`RuntimeError`|The archive is prepared for composition.|
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`OSError`|An I/O error occurs.|

### Remarks

Read from the stream to get the original content of a file. See examples section.

## See Also

* module [aspose.zip.lz4](/zip/python-net/aspose.zip.lz4/)
* class [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/)

