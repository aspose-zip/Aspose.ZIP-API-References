---
title: extract method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip.cab/cabentry/extract/
---

<a id="member-extract"></a>

## extract(destination) {#member-extract-c3b66a25d8420f078968}

Extracts the entry to the stream provided.

```python
def extract(self, destination: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination`|`typing.BinaryIO`|Destination stream. Must be writable.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination` does not support writing.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|Stream initialization failed due to wrong data.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The archive is corrupted.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.|
|`RuntimeError`|The entry belongs to an archive prepared for composition.|
|`RuntimeError`|Thrown if the source stream has been disposed.|

## extract(path) {#member-extract-4408f462fcbd2927374e}

Extracts the entry to the filesystem by the path provided.

```python
def extract(self, path: str | os.PathLike[str], /) -> pathlib.Path:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to destination file. If the file already exists, it will be overwritten.|

### Returns

The file info of a composed file.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.Stream initialization failed due to wrong data.|
|`FileNotFoundError`|The file is not found.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The archive is corrupted.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.|
|`RuntimeError`|The entry belongs to an archive prepared for composition.|
|`RuntimeError`|Thrown if the source stream has been disposed.|

## See Also

* module [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* class [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/)

