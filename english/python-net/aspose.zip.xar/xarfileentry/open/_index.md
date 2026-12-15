---
title: open method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.xar/xarfileentry/open/
---

<a id="member-open"></a>

## XarFileEntry.open method {#member-open-4ef9083ee407a24c2366}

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
|`RuntimeError`|Thrown if the source stream has been disposed.|

### Remarks

Read from the stream to get the original content of a file. See examples section.

## See Also

* module [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* class [XarFileEntry](/zip/python-net/aspose.zip.xar/xarfileentry/)

