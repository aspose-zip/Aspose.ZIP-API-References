---
title: XzArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.xz/xzarchive/__init__/
---

<a id="member-__init__"></a>

## XzArchive(settings) {#member-__init__-b1b618434a3687609774}

Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class and composes the archive in xz format.

```python
def __init__(self, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`settings`|[`aspose.zip.xz.settings.XzArchiveSettings`](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) `\| None`|Set of setting particular xz archive: dictionary size, block size, check type.|

## XzArchive(source, options) {#member-__init__-9bba4847d4f0a7b1e14e}

Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class prepared for decompressing.

```python
def __init__(self, source: typing.BinaryIO, options: aspose.zip.xz.settings.XzLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source`|`typing.BinaryIO`|The source of the archive.|
|`options`|[`aspose.zip.xz.settings.XzLoadOptions`](/zip/python-net/aspose.zip.xz.settings/xzloadoptions/) `\| None`|Options to load the archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source` is not seekable.|
|`ValueError`|`source` is `None`.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown if the source stream has been closed.|
|`OSError`|An I/O error occurs.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The data is invalid or corrupted.|

### Remarks

This constructor does not decompress. See [aspose.zip.xz.XzArchive.extract](/zip/python-net/aspose.zip.xz/xzarchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## XzArchive(path, options) {#member-__init__-d3d42b6cdc110754f0bd}

Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class prepared for decompressing.

```python
def __init__(self, path: str | os.PathLike[str], options: aspose.zip.xz.settings.XzLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|Path to the source of the archive.|
|`options`|[`aspose.zip.xz.settings.XzLoadOptions`](/zip/python-net/aspose.zip.xz.settings/xzloadoptions/) `\| None`|Options to load the archive with.|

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
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|

### Remarks

This constructor does not decompress. See [aspose.zip.xz.XzArchive.extract](/zip/python-net/aspose.zip.xz/xzarchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## See Also

* module [aspose.zip.xz](/zip/python-net/aspose.zip.xz/)
* class [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/)

