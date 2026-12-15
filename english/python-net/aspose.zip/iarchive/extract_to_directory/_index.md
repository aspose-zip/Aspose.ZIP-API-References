---
title: extract_to_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip/iarchive/extract_to_directory/
---

<a id="member-extract_to_directory"></a>

## IArchive.extract\_to\_directory method {#member-extract_to_directory-1c74f84d04012752393d}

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
|`ValueError`|`destination_directory` is null.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|If the directory does not exist, a path contains a colon character (:) that is not part of a drive label ("C:\\").|
|`ValueError`|`destination_directory` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).|
|`OSError`|The directory specified by path is a file. -or- The network name is not known.|

### Remarks

If the directory does not exist, it will be created.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [IArchive](/zip/python-net/aspose.zip/iarchive/)

