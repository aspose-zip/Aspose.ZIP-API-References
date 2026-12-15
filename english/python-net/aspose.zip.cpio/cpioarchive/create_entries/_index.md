---
title: create_entries method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.zip.cpio/cpioarchive/create_entries/
---

<a id="member-create_entries"></a>

## CpioArchive.create\_entries method {#member-create_entries-d87af8181f91aa40360b}

Adds to the archive all the files and directories recursively in the directory given.

```python
def create_entries(self, source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.cpio.CpioArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_directory`|`str \| os.PathLike[str]`|Directory to compress.|
|`include_root_directory`|`bool`|Indicates whether to include the root directory itself or not.|

### Returns

Cpio entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_directory` is null.|
|`ValueError`|`source_directory` contains invalid characters such as ", &lt;, &gt;, or \|.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. The specified path, file name, or both are too long.|
|`OSError`|`source_directory` stands for a file, not for a directory.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

