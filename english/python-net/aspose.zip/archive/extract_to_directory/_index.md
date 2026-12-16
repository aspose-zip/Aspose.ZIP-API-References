---
title: extract_to_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip/archive/extract_to_directory/
---

<a id="member-extract_to_directory"></a>

## Archive.extract\_to\_directory method {#member-extract_to_directory-8a1cad4c5f3cb369a44a}

Extracts all the files in the archive to the directory provided.

```python
def extract_to_directory(self, arg0: str | os.PathLike[str]) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`str \| os.PathLike[str]`|The path to the directory to place the extracted files in.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`arg0` is `None`.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").|
|`ValueError`|The path is empty, consists solely of whitespace, or contains invalid characters.|
|`OSError`|The directory specified by path is a file. -or- The network name is not known.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong password has been supplied. - or - Archive is corrupted.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

### Remarks

If the directory does not exist, it will be created.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [Archive](/zip/python-net/aspose.zip/archive/)

