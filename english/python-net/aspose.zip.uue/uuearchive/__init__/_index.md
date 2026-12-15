---
title: UueArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.uue/uuearchive/__init__/
---

<a id="member-__init__"></a>

## UueArchive() {#member-__init__-b27ab29cd4fdf9aa441a}

Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class prepared for encoding.

```python
def __init__(self) -> None:
    ...
```

## UueArchive(source\_stream) {#member-__init__-4e75064c7ebe7ed6bcc2}

Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class prepared for decoding.

```python
def __init__(self, source_stream: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|

### Remarks

This constructor does not decode. See [aspose.zip.uue.UueArchive.open](/zip/python-net/aspose.zip.uue/uuearchive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## UueArchive(path) {#member-__init__-1b7b370ef9a4ade71e8a}

Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class.

```python
def __init__(self, path: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|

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

This constructor does not decompress. See [aspose.zip.uue.UueArchive.open](/zip/python-net/aspose.zip.uue/uuearchive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## See Also

* module [aspose.zip.uue](/zip/python-net/aspose.zip.uue/)
* class [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/)

