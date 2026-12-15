---
title: create_entries method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.zip.cab/cabarchive/create_entries/
---

<a id="member-create_entries"></a>

## CabArchive.create\_entries method {#member-create_entries-8abdf77f3bc2a2a56c18}

Adds to the archive all files recursively from the specified directory path.

```python
def create_entries(self, source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.cab.CabArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_directory`|`str \| os.PathLike[str]`|Directory path to compress.|
|`include_root_directory`|`bool`|Indicates whether to include the root directory name in entry paths.|

### Returns

The current [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`ValueError`|`source_directory` is null.|
|`FileNotFoundError`|`source_directory` cannot be found.|
|`PermissionError`|Access to `source_directory` is denied.|
|`OSError`|The specified `source_directory` exceeds the system-defined maximum length.|
|`ValueError`|`source_directory` is empty, contains only white spaces, or contains invalid characters.|
|`OSError`|An I/O error occurs while accessing `source_directory`.|
|`RuntimeError`|The archive is prepared for extraction and cannot add entries.|

## See Also

* module [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* class [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/)

