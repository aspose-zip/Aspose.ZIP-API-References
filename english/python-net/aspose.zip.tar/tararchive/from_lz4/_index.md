---
title: from_lz4 method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 130
url: /python-net/aspose.zip.tar/tararchive/from_lz4/
---

<a id="member-from_lz4"></a>

## from\_lz4(source) {#member-from_lz4-d9491d187843ef040923}

Extracts supplied LZ4 archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. 

Important: LZ4 archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.

```python
@staticmethod
def from_lz4(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive:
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
|`ValueError`|Cannot read from `source`|
|`ValueError`|`source` is null.|
|`EOFError`|`source` is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The `source` has the wrong signature.|
|`RuntimeError`|Thrown if the source stream has been disposed.|

### Remarks

LZ4 extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

## from\_lz4(path) {#member-from_lz4-facb7017ebfc641b45eb}

Extracts supplied LZ4 archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. 

Important: LZ4 archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.

```python
@staticmethod
def from_lz4(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive:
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
|`EOFError`|The file is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The file has the wrong signature.|
|`OSError`|An I/O error occurred while opening the file.|
|`RuntimeError`|The archive is prepared for composition.|

### Remarks

LZ4 extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

