---
title: LzipArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lzip/lziparchive/__init__/
---

<a id="member-__init__"></a>

## LzipArchive(settings) {#member-__init__-1a22e7ec7bd3371995e3}

Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/).

```python
def __init__(self, settings: aspose.zip.lzip.LzipArchiveSettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`settings`|[`aspose.zip.lzip.LzipArchiveSettings`](/zip/python-net/aspose.zip.lzip/lziparchivesettings/) `\| None`|Setting of particular lzip archive with definition of dictionary size.|

## LzipArchive(source\_stream, options) {#member-__init__-a8bafebbfaba357706fc}

Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/) class prepared for decompressing.

```python
def __init__(self, source_stream: typing.BinaryIO, options: aspose.zip.lzip.LzipLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`options`|[`aspose.zip.lzip.LzipLoadOptions`](/zip/python-net/aspose.zip.lzip/lziploadoptions/) `\| None`|Options to load the archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is not seekable.|
|`ValueError`|`source_stream` is `None`.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Headers do not match lzip type of archive.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown if the source stream has been closed.|
|`OSError`|An I/O error occurs.|

### Remarks

This constructor does not decompress. See [aspose.zip.lzip.LzipArchive.extract](/zip/python-net/aspose.zip.lzip/lziparchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## LzipArchive(path, options) {#member-__init__-0846936e29de1ab447fd}

Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/) class prepared for decompressing.

```python
def __init__(self, path: str | os.PathLike[str], options: aspose.zip.lzip.LzipLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|Path to the source of the archive.|
|`options`|[`aspose.zip.lzip.LzipLoadOptions`](/zip/python-net/aspose.zip.lzip/lziploadoptions/) `\| None`|Options to load the archive with.|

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
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Headers do not match lzip type of archive.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

### Remarks

This constructor does not decompress. See [aspose.zip.lzip.LzipArchive.extract](/zip/python-net/aspose.zip.lzip/lziparchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## See Also

* module [aspose.zip.lzip](/zip/python-net/aspose.zip.lzip/)
* class [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/)

