---
title: CpioArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.cpio/cpioarchive/__init__/
---

<a id="member-__init__"></a>

## CpioArchive() {#member-__init__-7ba67d96d19c85004b50}

Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class.

```python
def __init__(self) -> None:
    ...
```

## CpioArchive(source\_stream) {#member-__init__-5f39ab9a30772f454bfc}

Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive. It must be seekable.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is null.|
|`ValueError`|`source_stream` is not seekable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|`source_stream` is not valid cpio archive.|
|`EOFError`|Thrown when the end of the stream is reached before all header bytes or name bytes have been read.|
|`RuntimeError`|Thrown if the source stream has been disposed.|
|`OSError`|An I/O error occurs.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.cpio.CpioEntry.open](/zip/python-net/aspose.zip.cpio/cpioentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## CpioArchive(path) {#member-__init__-41665c8b5ee7da206a00}

Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class and composes an entry list can be extracted from the archive.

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
|`FileNotFoundError`|The file is not found.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|
|`EOFError`|Thrown when the end of the stream is reached before all header bytes or name bytes have been read.|
|`RuntimeError`|Thrown if the source stream has been disposed.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.cpio.CpioEntry.open](/zip/python-net/aspose.zip.cpio/cpioentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

