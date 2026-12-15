---
title: create_entries method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.sevenzip/sevenziparchive/create_entries/
---

<a id="member-create_entries"></a>

## SevenZipArchive.create\_entries method {#member-create_entries-421d7865f292ccd7821a}

Adds to the archive all files and directories recursively in the directory given.

```python
def create_entries(self, source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.sevenzip.SevenZipArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_directory`|`str \| os.PathLike[str]`|Directory to compress.|
|`include_root_directory`|`bool`|Indicates whether to include the root directory itself or not.|

### Returns

The archive with entries composed.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`ValueError`|`source_directory` is `null`.|

## See Also

* module [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* class [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/)

