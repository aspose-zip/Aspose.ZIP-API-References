---
title: extract method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip.iso/isoentry/extract/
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
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|Raises if the entry does not represent a file.|
|`ValueError`|Supplied stream does not support writing.|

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

System.IO.FileInfo instance containing extracted data.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`FileNotFoundError`|The file is not found.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|
|`RuntimeError`|Archive headers and service information were not read.|

## See Also

* module [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* class [IsoEntry](/zip/python-net/aspose.zip.iso/isoentry/)

