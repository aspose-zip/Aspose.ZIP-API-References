---
title: LhaArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lha/lhaarchive/__init__/
---

<a id="member-__init__"></a>

## LhaArchive(source\_stream, load\_options) {#member-__init__-73e0460aa37cdfa20e7c}

Initializes a new instance of the [LhaArchive](/zip/python-net/aspose.zip.lha/lhaarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.lha.LhaLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|`aspose.zip.lha.LhaLoadOptions \| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is null|
|`ValueError`|`source_stream` is unseekable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Inappropriate data found.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown when the object has been disposed.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.lha.LhaArchiveEntry.extract](/zip/python-net/aspose.zip.lha/lhaarchiveentry/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## LhaArchive(path, load\_options) {#member-__init__-251f404eda8e4fb683b6}

Initializes a new instance of the [LhaArchive](/zip/python-net/aspose.zip.lha/lhaarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.lha.LhaLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The fully qualified or the relative path to the archive file.|
|`load_options`|`aspose.zip.lha.LhaLoadOptions \| None`|Options to load existing archive with.|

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
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The file is corrupted.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown when the object has been disposed.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.lha.LhaArchiveEntry.extract](/zip/python-net/aspose.zip.lha/lhaarchiveentry/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## See Also

* module [aspose.zip.lha](/zip/python-net/aspose.zip.lha/)
* class [LhaArchive](/zip/python-net/aspose.zip.lha/lhaarchive/)

