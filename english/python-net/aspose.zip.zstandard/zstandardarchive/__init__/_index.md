---
title: ZstandardArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.zstandard/zstandardarchive/__init__/
---

<a id="member-__init__"></a>

## ZstandardArchive() {#member-__init__-7fae49c4a4c148e7ca2d}

Initializes a new instance of the [ZstandardArchive](/zip/python-net/aspose.zip.zstandard/zstandardarchive/) class prepared for compressing.

```python
def __init__(self) -> None:
    ...
```

## ZstandardArchive(source\_stream, options) {#member-__init__-5f6d12d9e8e3a56d9a8c}

Initializes a new instance of the [ZstandardArchive](/zip/python-net/aspose.zip.zstandard/zstandardarchive/) class prepared for decompressing.

```python
def __init__(self, source_stream: typing.BinaryIO, options: aspose.zip.zstandard.ZstandardLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`options`|`aspose.zip.zstandard.ZstandardLoadOptions \| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Thrown if the source stream has been disposed.|
|`EOFError`|Thrown when the end of the stream is reached unexpectedly.|
|`OSError`|An I/O error occurs.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|

### Remarks

This constructor does not decompress. See [aspose.zip.zstandard.ZstandardArchive.open](/zip/python-net/aspose.zip.zstandard/zstandardarchive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## ZstandardArchive(path, options) {#member-__init__-ecc2281d73e87ae4efc5}

Initializes a new instance of the [ZstandardArchive](/zip/python-net/aspose.zip.zstandard/zstandardarchive/) class.

```python
def __init__(self, path: str | os.PathLike[str], options: aspose.zip.zstandard.ZstandardLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`options`|`aspose.zip.zstandard.ZstandardLoadOptions \| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`EOFError`|Thrown when the end of the stream is reached unexpectedly.|
|`FileNotFoundError`|The file is not found.|
|`OSError`|The file is already open.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|

### Remarks

This constructor does not decompress. See [aspose.zip.zstandard.ZstandardArchive.open](/zip/python-net/aspose.zip.zstandard/zstandardarchive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## See Also

* module [aspose.zip.zstandard](/zip/python-net/aspose.zip.zstandard/)
* class [ZstandardArchive](/zip/python-net/aspose.zip.zstandard/zstandardarchive/)

