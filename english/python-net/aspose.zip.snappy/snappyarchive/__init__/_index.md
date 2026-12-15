---
title: SnappyArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.snappy/snappyarchive/__init__/
---

<a id="member-__init__"></a>

## SnappyArchive() {#member-__init__-4ed4f2f05d224403d7c5}

Initializes a new instance of the [SnappyArchive](/zip/python-net/aspose.zip.snappy/snappyarchive/) class prepared for compressing.

```python
def __init__(self) -> None:
    ...
```

## SnappyArchive(source) {#member-__init__-4d52701f992baf23cd6e}

Initializes a new instance of the [SnappyArchive](/zip/python-net/aspose.zip.snappy/snappyarchive/) class prepared for decompressing.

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
|`ValueError`|`source` is not seekable.|
|`ValueError`|`source` is null.|

### Remarks

This constructor does not decompress. See [aspose.zip.snappy.SnappyArchive.extract](/zip/python-net/aspose.zip.snappy/snappyarchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## SnappyArchive(path) {#member-__init__-7f504386793cce28240b}

Initializes a new instance of the [SnappyArchive](/zip/python-net/aspose.zip.snappy/snappyarchive/) class prepared for decompressing.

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
|`FileNotFoundError`|The file is not found.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|

### Remarks

This constructor does not decompress. See [aspose.zip.snappy.SnappyArchive.extract](/zip/python-net/aspose.zip.snappy/snappyarchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## See Also

* module [aspose.zip.snappy](/zip/python-net/aspose.zip.snappy/)
* class [SnappyArchive](/zip/python-net/aspose.zip.snappy/snappyarchive/)

