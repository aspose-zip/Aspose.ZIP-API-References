---
title: EggArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.egg/eggarchive/__init__/
---

<a id="member-__init__"></a>

## EggArchive(stream, load\_options) {#member-__init__-4b51137ee541c33f1143}

Initializes a new instance of the [EggArchive](/zip/python-net/aspose.zip.egg/eggarchive/) class from a stream.

```python
def __init__(self, stream: typing.BinaryIO, load_options: aspose.zip.egg.EggArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The EGG archive stream. The stream must support reading and seeking.|
|`load_options`|`aspose.zip.egg.EggArchiveLoadOptions \| None`|Options to load the archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`stream` is null.|
|`ValueError`|`stream` is not readable and seekable.|

## EggArchive(path, load\_options) {#member-__init__-1f8c12a3b23f6c4488b3}

Initializes a new instance of the [EggArchive](/zip/python-net/aspose.zip.egg/eggarchive/) class from a file path.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.egg.EggArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|Path to the EGG archive file.|
|`load_options`|`aspose.zip.egg.EggArchiveLoadOptions \| None`|Options to load the archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`FileNotFoundError`|The file does not exist.The file is not found.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|

## See Also

* module [aspose.zip.egg](/zip/python-net/aspose.zip.egg/)
* class [EggArchive](/zip/python-net/aspose.zip.egg/eggarchive/)

