---
title: create_entries method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip/archive/create_entries/
---

<a id="member-create_entries"></a>

## Archive.create\_entries method {#member-create_entries-717274498de2cf1b2563}

Add to the archive all files and directories recursively in the directory given.

```python
def create_entries(self, source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.Archive:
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
|`RuntimeError`|Thrown if the archive has been disposed.|
|`ValueError`|`source_directory` contains invalid characters such as ", &lt;, &gt;, or \|.|
|`ValueError`|`source_directory` is `null`.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [Archive](/zip/python-net/aspose.zip/archive/)

