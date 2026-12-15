---
title: set_source method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip.xz/xzarchive/set_source/
---

<a id="member-set_source"></a>

## set\_source(source) {#member-set_source-1820724610f8e597102b}

Sets the content to be compressed within the archive.

```python
def set_source(self, source: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source`|`typing.BinaryIO`|The input stream for the archive.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`ValueError`|The `source` stream is unseekable.|

## set\_source(source\_path) {#member-set_source-d1995d017600f603bb70}

Sets the content to be compressed within the archive.

```python
def set_source(self, source_path: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_path`|`str \| os.PathLike[str]`|Path to file which will be opened as input stream.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`ValueError`|`source_path` is null.|
|`ValueError`|The `source_path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `source_path` is denied.|
|`OSError`|The specified `source_path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `source_path` contains a colon (:) in the middle of the string.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|`OSError`|The file is already open.|

## See Also

* module [aspose.zip.xz](/zip/python-net/aspose.zip.xz/)
* class [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/)

