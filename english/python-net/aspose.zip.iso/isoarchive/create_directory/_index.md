---
title: create_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.zip.iso/isoarchive/create_directory/
---

<a id="member-create_directory"></a>

## IsoArchive.create\_directory method {#member-create_directory-7dbaf29fc63f3cbad51f}

Adds a directory to the ISO image.

```python
def create_directory(self, arg0: str) -> aspose.zip.iso.IsoEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`str`|Path of the directory in the ISO.|

### Returns

The ISO entry composed.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive is opened for extraction.|
|`ValueError`|`name` is null or empty.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

## See Also

* module [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* class [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/)

