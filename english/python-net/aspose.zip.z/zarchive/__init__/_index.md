---
title: ZArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.z/zarchive/__init__/
---

<a id="member-__init__"></a>

## ZArchive() {#member-__init__-5a899fea3ac4400c2abf}

Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for compressing.

```python
def __init__(self) -> None:
    ...
```

## ZArchive(source, load\_options) {#member-__init__-50b3ca78c8b365618e0b}

Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for decompressing.

```python
def __init__(self, source: typing.BinaryIO, load_options: aspose.zip.z.ZArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|`aspose.zip.z.ZArchiveLoadOptions \| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source` is not seekable.|
|`ValueError`|`source` is null.|

### Remarks

This constructor does not decompress. See [aspose.zip.z.ZArchive.extract](/zip/python-net/aspose.zip.z/zarchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## ZArchive(path, load\_options) {#member-__init__-df070e33b2fe98bad1eb}

Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for decompressing.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.z.ZArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|Path to the source of the archive.|
|`load_options`|`aspose.zip.z.ZArchiveLoadOptions \| None`|The options to load archive with.|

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

This constructor does not decompress. See [aspose.zip.z.ZArchive.extract](/zip/python-net/aspose.zip.z/zarchive/extract/#member-extract-c3b66a25d8420f078968) method for decompressing.

## See Also

* module [aspose.zip.z](/zip/python-net/aspose.zip.z/)
* class [ZArchive](/zip/python-net/aspose.zip.z/zarchive/)

