---
title: RarArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.rar/rararchive/__init__/
---

<a id="member-__init__"></a>

## RarArchive(source\_stream, load\_options) {#member-__init__-583bf3302686df73d7dd}

Initializes a new instance of the [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.rar.RarArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|`aspose.zip.rar.RarArchiveLoadOptions \| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is not seekable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong signature for archive. - or - The file is not a RAR archive.|
|`RuntimeError`|Thrown when the stream has been disposed.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.rar.RarArchiveEntry.open](/zip/python-net/aspose.zip.rar/rararchiveentry/open/#member-open-6f3acd7e75507ebcbcc4) method for decompressing.

## RarArchive(path, load\_options) {#member-__init__-62c344e30d2a74a08075}

Initializes a new instance of the [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.rar.RarArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The fully qualified or the relative path to the archive file.|
|`load_options`|`aspose.zip.rar.RarArchiveLoadOptions \| None`|Options to load existing archive with.|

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
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.rar.RarArchiveEntry.open](/zip/python-net/aspose.zip.rar/rararchiveentry/open/#member-open-6f3acd7e75507ebcbcc4) method for decompressing.

## See Also

* module [aspose.zip.rar](/zip/python-net/aspose.zip.rar/)
* class [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/)

