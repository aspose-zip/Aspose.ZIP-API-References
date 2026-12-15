---
title: ArjArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.arj/arjarchive/__init__/
---

<a id="member-__init__"></a>

## ArjArchive(extraction\_source, load\_options) {#member-__init__-3f800c2fe9f132c8d53b}

Initializes a new instance of the [ArjArchive](/zip/python-net/aspose.zip.arj/arjarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, extraction_source: typing.BinaryIO, load_options: aspose.zip.arj.ArjLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`extraction_source`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|`aspose.zip.arj.ArjLoadOptions \| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`extraction_source` is null.|
|`ValueError`|&gt;`extraction_source` does not support seeking.|
|`EOFError`|Thrown when the end of the stream is reached before all ARJ headers have been read.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong signature for archive. - or - The file is not an ARJ archive.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|The archive is garbled.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.arj.ArjEntryPlain.extract](/zip/python-net/aspose.zip.arj/arjentryplain/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## ArjArchive(path, load\_options) {#member-__init__-eb4991c2f1f3b2603335}

Initializes a new instance of the [ArjArchive](/zip/python-net/aspose.zip.arj/arjarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.arj.ArjLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`load_options`|`aspose.zip.arj.ArjLoadOptions \| None`|Options to load existing archive with.|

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
|`EOFError`|Thrown when the end of the stream is reached before all header bytes or name bytes have been read.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The ARJ magic number is invalid or the header size is out of range.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.arj.ArjEntryPlain.extract](/zip/python-net/aspose.zip.arj/arjentryplain/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## See Also

* module [aspose.zip.arj](/zip/python-net/aspose.zip.arj/)
* class [ArjArchive](/zip/python-net/aspose.zip.arj/arjarchive/)

