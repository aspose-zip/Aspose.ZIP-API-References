---
title: XarArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.xar/xararchive/__init__/
---

<a id="member-__init__"></a>

## XarArchive(default\_compression\_settings) {#member-__init__-4e5282ac323e8d4df551}

Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class.

```python
def __init__(self, default_compression_settings: aspose.zip.xar.XarCompressionSettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`default_compression_settings`|[`aspose.zip.xar.XarCompressionSettings`](/zip/python-net/aspose.zip.xar/xarcompressionsettings/) `\| None`|The default compression settings, applyed to all entries of the archive.|

## XarArchive(source\_stream, load\_options) {#member-__init__-46f43679504565399269}

Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.xar.XarLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive. It must be seekable.|
|`load_options`|[`aspose.zip.xar.XarLoadOptions`](/zip/python-net/aspose.zip.xar/xarloadoptions/) `\| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is `None`.|
|`ValueError`|`source_stream` is not seekable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|`source_stream` is not valid xar archive.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown when the stream has been closed.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.xar.XarFileEntry.open](/zip/python-net/aspose.zip.xar/xarfileentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## XarArchive(path, load\_options) {#member-__init__-757c68f98cde12d26607}

Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.xar.XarLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`load_options`|[`aspose.zip.xar.XarLoadOptions`](/zip/python-net/aspose.zip.xar/xarloadoptions/) `\| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`FileNotFoundError`|The file is not found.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|File at `path` is not valid xar archive.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.xar.XarFileEntry.open](/zip/python-net/aspose.zip.xar/xarfileentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## See Also

* module [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* class [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/)

