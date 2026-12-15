---
title: create_entries method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.zip.xar/xararchive/create_entries/
---

<a id="member-create_entries"></a>

## XarArchive.create\_entries method {#member-create_entries-1fc2a55b4f454c8c142b}

Adds to the archive all the files and directories recursively in the directory given.

```python
def create_entries(self, source_directory: str | os.PathLike[str], include_root_directory: bool = True, compression_settings: aspose.zip.xar.XarCompressionSettings | None = None, /) -> aspose.zip.xar.XarArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_directory`|`str \| os.PathLike[str]`|Directory to compress.|
|`include_root_directory`|`bool`|Indicates whether to include the root directory itself or not.|
|`compression_settings`|`aspose.zip.xar.XarCompressionSettings \| None`|The compression settings used for added [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/) items.|

### Returns

Xar entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_directory` is null.|
|`ValueError`|`source_directory` contains invalid characters such as ", &lt;, &gt;, or \|.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. The specified path, file name, or both are too long.|
|`OSError`|`source_directory` stands for a file, not for a directory.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

## See Also

* module [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* class [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/)

