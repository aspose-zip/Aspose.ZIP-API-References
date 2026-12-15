---
title: from_l_zip method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip.tar/tararchive/from_l_zip/
---

<a id="member-from_l_zip"></a>

## from\_l\_zip(source) {#member-from_l_zip-31704f7808bc9cf65516}

Extracts supplied lzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. 

Important: lzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.

```python
@staticmethod
def from_l_zip(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive:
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
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The archive is corrupted.|
|`ValueError`|`source` is not seekable.|
|`ValueError`|`source` is null.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown if the source stream has been disposed.|
|`OSError`|An I/O error occurs.|
|`RuntimeError`|Archive headers and service information were not read.|

### Remarks

Lzip extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

## from\_l\_zip(path) {#member-from_l_zip-b0368da9b5c15e157b6c}

Extracts supplied lzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. 

Important: lzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.

```python
@staticmethod
def from_l_zip(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive:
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
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The archive is corrupted.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`OSError`|An I/O error occurs.|
|`RuntimeError`|Archive headers and service information were not read.|

### Remarks

Lzip extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

