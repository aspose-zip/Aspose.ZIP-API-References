---
title: from_xz method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 150
url: /python-net/aspose.zip.tar/tararchive/from_xz/
---

<a id="member-from_xz"></a>

## from\_xz(source) {#member-from_xz-16b13793d9617127d5a0}

Extracts supplied xz format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. 

Important: xz archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.

```python
@staticmethod
def from_xz(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source`|`typing.BinaryIO`|The source of the archive.|

### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown if the source stream has been disposed.|
|`ValueError`|`source` is null.|
|`OSError`|An I/O error occurs.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|
|`RuntimeError`|Archive headers and service information were not read.|

### Remarks

Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

## from\_xz(path) {#member-from_xz-953942cd744fd7bb1294}

Extracts supplied xz format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. 

Important: xz archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.

```python
@staticmethod
def from_xz(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|

### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` is in an invalid format.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`OSError`|An I/O error occurred while opening the file.|

### Remarks

Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

