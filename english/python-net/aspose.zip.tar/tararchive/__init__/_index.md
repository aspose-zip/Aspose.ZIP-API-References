---
title: TarArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.tar/tararchive/__init__/
---

<a id="member-__init__"></a>

## TarArchive() {#member-__init__-a23a4fa2d4ee9d6db1c3}

Initializes a new instance of the [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) class.

```python
def __init__(self) -> None:
    ...
```

## TarArchive(source\_stream, load\_options) {#member-__init__-99a5073eb68a1657b3d0}

Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.tar.TarLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive. It must be seekable.|
|`load_options`|`aspose.zip.tar.TarLoadOptions \| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is not seekable.|
|`ValueError`|`source_stream` is null.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.tar.TarEntry.open](/zip/python-net/aspose.zip.tar/tarentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## TarArchive(path, load\_options) {#member-__init__-1b5e24890faa8f644bdf}

Initializes a new instance of the [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.tar.TarLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`load_options`|`aspose.zip.tar.TarLoadOptions \| None`|Options to load existing archive with.|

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

### Remarks

This constructor does not unpack any entry. See [aspose.zip.tar.TarEntry.open](/zip/python-net/aspose.zip.tar/tarentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

