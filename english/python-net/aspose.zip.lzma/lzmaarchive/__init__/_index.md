---
title: LzmaArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lzma/lzmaarchive/__init__/
---

<a id="member-__init__"></a>

## LzmaArchive(settings) {#member-__init__-4bdd7ed95c735ef88dd0}

Initializes a new instance of the [LzmaArchive](/zip/python-net/aspose.zip.lzma/lzmaarchive/) class and composes the archive in lzma format.

```python
def __init__(self, settings: aspose.zip.lzma.LzmaArchiveSettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`settings`|`aspose.zip.lzma.LzmaArchiveSettings \| None`|Set of setting particular lzma archive.|

## LzmaArchive(source) {#member-__init__-62c2a4ee2f7204b843d5}

Initializes a new instance of the [LzmaArchive](/zip/python-net/aspose.zip.lzma/lzmaarchive/) class prepared for decompressing.

```python
def __init__(self, source: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source`|`typing.BinaryIO`|The source of the archive.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source` is null.|

### Remarks

This constructor does not decompress. See [aspose.zip.lzma.LzmaArchive.extract](/zip/python-net/aspose.zip.lzma/lzmaarchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## LzmaArchive(path) {#member-__init__-3efaead09eab4b584d18}

Initializes a new instance of the [LzmaArchive](/zip/python-net/aspose.zip.lzma/lzmaarchive/) class prepared for decompressing.

```python
def __init__(self, path: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|Path to the source of the archive.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|`OSError`|The file is already open.|

### Remarks

This constructor does not decompress. See [aspose.zip.lzma.LzmaArchive.extract](/zip/python-net/aspose.zip.lzma/lzmaarchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## See Also

* module [aspose.zip.lzma](/zip/python-net/aspose.zip.lzma/)
* class [LzmaArchive](/zip/python-net/aspose.zip.lzma/lzmaarchive/)

