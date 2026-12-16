---
title: CabArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.cab/cabarchive/__init__/
---

<a id="member-__init__"></a>

## CabArchive(settings) {#member-__init__-28f2a0ee80a34c685e38}

Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class prepared for compressing.

```python
def __init__(self, settings: aspose.zip.cab.CabEntrySettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`settings`|[`aspose.zip.cab.CabEntrySettings`](/zip/python-net/aspose.zip.cab/cabentrysettings/) `\| None`| |

## CabArchive(source\_stream, load\_options) {#member-__init__-920529ab23242bdfbd22}

Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.cab.CabLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive. It must be seekable.|
|`load_options`|[`aspose.zip.cab.CabLoadOptions`](/zip/python-net/aspose.zip.cab/cabloadoptions/) `\| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is `None`.|
|`ValueError`|`source_stream` is not seekable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|`source_stream` is not valid CAB archive.|
|`EOFError`|The stream is too short.|
|`RuntimeError`|Thrown when the stream has been closed.|
|`OSError`|An I/O error occurs.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|The stream does not support seeking, such as if the stream is constructed from a pipe or console output.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.cab.CabEntry.open](/zip/python-net/aspose.zip.cab/cabentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## CabArchive(path, load\_options) {#member-__init__-b7f258651e91cecfd1ad}

Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.cab.CabLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`load_options`|[`aspose.zip.cab.CabLoadOptions`](/zip/python-net/aspose.zip.cab/cabloadoptions/) `\| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`FileNotFoundError`|The file is not found.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|
|`EOFError`|The file is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The CAB magic number is invalid or header size doesn't match.|

### Remarks

This constructor does not unpack any entry. See [aspose.zip.cab.CabEntry.open](/zip/python-net/aspose.zip.cab/cabentry/open/#member-open-4ef9083ee407a24c2366) method for unpacking.

## See Also

* module [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* class [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/)

