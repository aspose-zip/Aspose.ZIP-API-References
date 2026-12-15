---
title: extract_to_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.apple/applearchive/extract_to_directory/
---

<a id="member-extract_to_directory"></a>

## AppleArchive.extract\_to\_directory method {#member-extract_to_directory-1c74f84d04012752393d}

Extracts all the files in the archive to the directory provided.

```python
def extract_to_directory(self, destination_directory: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_directory`|`str \| os.PathLike[str]`|The path to the directory to place the extracted files in.|

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|The stream ends unexpectedly during extraction of a solid archive.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The archive data is malformed, an entry path is unsafe, or a symbolic link is unsafe.|

## See Also

* module [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* class [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/)

