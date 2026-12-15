---
title: open method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip/archiveentry/open/
---

<a id="member-open"></a>

## ArchiveEntry.open method {#member-open-6f3acd7e75507ebcbcc4}

Opens the entry for extraction and provides a stream with decompressed entry content.

```python
def open(self, password: str | None = None) -> typing.BinaryIO:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`password`|`str \| None`|Optional password for decryption.|

### Returns

The stream that represents the contents of the entry.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive is in an incorrect state.|
|`RuntimeError`|Thrown if the archive has been disposed.|

### Remarks

Read from the stream to get the original content of a file. See examples section.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/)

