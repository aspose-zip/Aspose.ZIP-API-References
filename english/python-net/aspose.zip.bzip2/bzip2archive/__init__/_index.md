---
title: Bzip2Archive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.bzip2/bzip2archive/__init__/
---

<a id="member-__init__"></a>

## Bzip2Archive() {#member-__init__-a23e31762588d974e212}

Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for compressing.

```python
def __init__(self) -> None:
    ...
```

## Bzip2Archive(source\_stream, load\_options) {#member-__init__-d4c83b7fefc9f05f3498}

Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for decompressing.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.bzip2.Bzip2LoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|`aspose.zip.bzip2.Bzip2LoadOptions \| None`|The options to load archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Premature stream end.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong signature bytes.|
|`OSError`|An I/O error occurs.|
|`ValueError`|`source_stream` is null.|

### Remarks

This constructor does not decompress. See [aspose.zip.bzip2.Bzip2Archive.open](/zip/python-net/aspose.zip.bzip2/bzip2archive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## Bzip2Archive(path, load\_options) {#member-__init__-8b95a8eb0c0581ddc3f5}

Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for decompressing.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.bzip2.Bzip2LoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`load_options`|`aspose.zip.bzip2.Bzip2LoadOptions \| None`|The options to load archive with.|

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
|`EOFError`|Premature stream end.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong signature bytes.|

### Remarks

This constructor does not decompress. See [aspose.zip.bzip2.Bzip2Archive.open](/zip/python-net/aspose.zip.bzip2/bzip2archive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## See Also

* module [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* class [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/)

