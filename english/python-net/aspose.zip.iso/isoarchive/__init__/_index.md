---
title: IsoArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.iso/isoarchive/__init__/
---

<a id="member-__init__"></a>

## IsoArchive() {#member-__init__-e9247fd4d80e26e6102c}

Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and creates an empty ISO archive for adding new files and directories.

```python
def __init__(self) -> None:
    ...
```

## IsoArchive(source\_stream, load\_options) {#member-__init__-b2fca3499242ce9608f9}

Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and composes an entry list that can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.iso.IsoLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive. It must be seekable.|
|`load_options`|`aspose.zip.iso.IsoLoadOptions \| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is null.|
|`ValueError`|`source_stream` is not seekable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|`source_stream` is not a valid ISO archive.|
|`RuntimeError`|Thrown if the source stream has been disposed.|
|`EOFError`|Thrown when the end of the stream is reached unexpectedly.|
|`OSError`|An I/O error occurs.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|The stream does not support reading.|

### Remarks

This constructor does not unpack any entry.

## IsoArchive(path, load\_options) {#member-__init__-7c9f50f954966160565e}

Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and composes an entry list that can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.iso.IsoLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`load_options`|`aspose.zip.iso.IsoLoadOptions \| None`|The options to load archive with.|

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
|`EOFError`|The file is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|
|`RuntimeError`|Thrown if the source stream has been disposed.|

### Remarks

This constructor does not unpack any entry.

## See Also

* module [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* class [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/)

