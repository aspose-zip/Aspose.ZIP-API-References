---
title: LzxArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lzx/lzxarchive/__init__/
---

<a id="member-__init__"></a>

## LzxArchive(extraction\_source, load\_options) {#member-__init__-2ef3ea6b295f3088f333}

Initializes a new instance of the [LzxArchive](/zip/python-net/aspose.zip.lzx/lzxarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, extraction_source: typing.BinaryIO, load_options: aspose.zip.lzx.LzxLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`extraction_source`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|`aspose.zip.lzx.LzxLoadOptions \| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`extraction_source` is null.|
|`ValueError`|`extraction_source` does not support seeking.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong signature for archive. - or - The file is not a LZX archive.|
|`RuntimeError`|Thrown if the source stream has been disposed.Thrown if the stream has been closed.|
|`NotImplementedError`|Lzx archive contains merged entries.|
|`EOFError`|The `extraction_source` stream is too short.|
|`OSError`|An I/O error occurs.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.lzx.LzxArchiveEntry.extract](/zip/python-net/aspose.zip.lzx/lzxarchiveentry/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## LzxArchive(path, load\_options) {#member-__init__-94649cab529cbf4833f4}

Initializes a new instance of the [LzxArchive](/zip/python-net/aspose.zip.lzx/lzxarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.lzx.LzxLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The fully qualified or the relative path to the archive file.|
|`load_options`|`aspose.zip.lzx.LzxLoadOptions \| None`|Options to load existing archive with.|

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
|`NotImplementedError`|Lzx archive contains merged entries.|
|`EOFError`|The file is too short.|
|`RuntimeError`|Thrown if the stream has been closed.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.lzx.LzxArchiveEntry.extract](/zip/python-net/aspose.zip.lzx/lzxarchiveentry/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## See Also

* module [aspose.zip.lzx](/zip/python-net/aspose.zip.lzx/)
* class [LzxArchive](/zip/python-net/aspose.zip.lzx/lzxarchive/)

