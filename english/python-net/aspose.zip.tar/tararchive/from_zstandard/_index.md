---
title: from_zstandard method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 170
url: /python-net/aspose.zip.tar/tararchive/from_zstandard/
---

<a id="member-from_zstandard"></a>

## from\_zstandard(source) {#member-from_zstandard-4ef7e3fb8c599c143b8c}

Extracts supplied Zstandard archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. 

Important: Zstandard archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.

```python
@staticmethod
def from_zstandard(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive:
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
|`OSError`|Zstandard stream is corrupted or not readable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Data is corrupted.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

## from\_zstandard(path) {#member-from_zstandard-9c42c947d69a54c6722f}

Extracts supplied Zstandard archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. 

Important: Zstandard archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.

```python
@staticmethod
def from_zstandard(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive:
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
|`OSError`|Zstandard stream is corrupted or not readable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Data is corrupted.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

