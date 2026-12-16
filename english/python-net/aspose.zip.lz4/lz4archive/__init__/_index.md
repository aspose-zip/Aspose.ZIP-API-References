---
title: Lz4Archive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lz4/lz4archive/__init__/
---

<a id="member-__init__"></a>

## Lz4Archive(settings) {#member-__init__-1bf5e64d7a6648e1f149}

Initializes a new instance of the [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/) class prepared for compressing.

```python
def __init__(self, settings: aspose.zip.lz4.Lz4ArchiveSetting | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`settings`|[`aspose.zip.lz4.Lz4ArchiveSetting`](/zip/python-net/aspose.zip.lz4/lz4archivesetting/) `\| None`|The setting of the composed archive.|

## Lz4Archive(source\_stream, load\_options) {#member-__init__-73bc0150478549153742}

Initializes a new instance of the [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/) class prepared for decompressing.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.lz4.Lz4LoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|[`aspose.zip.lz4.Lz4LoadOptions`](/zip/python-net/aspose.zip.lz4/lz4loadoptions/) `\| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Cannot read from `source_stream`|
|`ValueError`|`source_stream` is `None`.|
|`EOFError`|`source_stream` is too short.|
|`RuntimeError`|Thrown when the stream has been closed.Thrown if the source stream has been closed.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The `source_stream` has wrong signature.|
|`OSError`|An I/O error occurs.|

### Remarks

This constructor does not decompress. See [aspose.zip.lz4.Lz4Archive.open](/zip/python-net/aspose.zip.lz4/lz4archive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## Lz4Archive(path, load\_options) {#member-__init__-b819d177ae3ee33bdd47}

Initializes a new instance of the [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/) class.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.lz4.Lz4LoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`load_options`|[`aspose.zip.lz4.Lz4LoadOptions`](/zip/python-net/aspose.zip.lz4/lz4loadoptions/) `\| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`EOFError`|The file is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Data in the file has the wrong signature.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|`OSError`|The file is already open.|

### Remarks

This constructor does not decompress. See [aspose.zip.lz4.Lz4Archive.open](/zip/python-net/aspose.zip.lz4/lz4archive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## See Also

* module [aspose.zip.lz4](/zip/python-net/aspose.zip.lz4/)
* class [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/)

