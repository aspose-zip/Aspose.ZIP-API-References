---
title: WimArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.wim/wimarchive/__init__/
---

<a id="member-__init__"></a>

## WimArchive(source\_stream, load\_options) {#member-__init__-3ecc3f8df2856d330082}

Initializes a new instance of the [WimArchive](/zip/python-net/aspose.zip.wim/wimarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.wim.WimLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive. It must be seekable.|
|`load_options`|`aspose.zip.wim.WimLoadOptions \| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is null.|
|`ValueError`|`source_stream` is not seekable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|`source_stream` is not valid wim archive.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown if the source stream has been disposed.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|Header indicates multipart archive.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.wim.WimFileEntry.open](/zip/python-net/aspose.zip.wim/wimfileentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## WimArchive(path, load\_options) {#member-__init__-1d3324b840b436657a3f}

Initializes a new instance of the [WimArchive](/zip/python-net/aspose.zip.wim/wimarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.wim.WimLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`load_options`|`aspose.zip.wim.WimLoadOptions \| None`|Options to load existing archive with.|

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
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Header indicates multipart archive.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.wim.WimFileEntry.open](/zip/python-net/aspose.zip.wim/wimfileentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## See Also

* module [aspose.zip.wim](/zip/python-net/aspose.zip.wim/)
* class [WimArchive](/zip/python-net/aspose.zip.wim/wimarchive/)

