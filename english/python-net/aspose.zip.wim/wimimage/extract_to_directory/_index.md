---
title: extract_to_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip.wim/wimimage/extract_to_directory/
---

<a id="member-extract_to_directory"></a>

## WimImage.extract\_to\_directory method {#member-extract_to_directory-8a1cad4c5f3cb369a44a}

Extracts all the files in the image to the directory provided.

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
|`ValueError`|path is null|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").|
|`ValueError`|path is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).|
|`OSError`|The directory specified by path is a file. -or- The network name is not known.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The archive is corrupted.|
|`RuntimeError`|Thrown if the source stream has been disposed.|
|`FileNotFoundError`|The specified path is invalid (for example, it is on an unmapped drive).|

### Remarks

If the directory does not exist, it will be created.

## See Also

* module [aspose.zip.wim](/zip/python-net/aspose.zip.wim/)
* class [WimImage](/zip/python-net/aspose.zip.wim/wimimage/)

