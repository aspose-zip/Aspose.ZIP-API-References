---
title: GzipArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.gzip/gziparchive/__init__/
---

<a id="member-__init__"></a>

## GzipArchive() {#member-__init__-904e78e646381a39e915}

Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for compressing.

```python
def __init__(self) -> None:
    ...
```

## GzipArchive(source\_stream, options) {#member-__init__-abc142f2cf590bbbdade}

Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.

```python
def __init__(self, source_stream: typing.BinaryIO, options: aspose.zip.gzip.GzipLoadOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`options`|`aspose.zip.gzip.GzipLoadOptions`|Options to load the archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is null.|
|`EOFError`|`source_stream` is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The `source_stream` has wrong signature.|
|`RuntimeError`|Thrown if the source stream has been disposed.|

### Remarks

This constructor does not decompress. See [aspose.zip.gzip.GzipArchive.open](/zip/python-net/aspose.zip.gzip/gziparchive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## GzipArchive(source\_stream, parse\_header) {#member-__init__-2dde23cd733dbe21533a}

Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.

```python
def __init__(self, source_stream: typing.BinaryIO, parse_header: bool = False, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`parse_header`|`bool`|Whether to parse stream header to figure out properties, including name. Makes sense for seekable stream only.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is null.|
|`EOFError`|`source_stream` is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The `source_stream` has wrong signature.|
|`RuntimeError`|Thrown if the source stream has been disposed.|

### Remarks

This constructor does not decompress. See [aspose.zip.gzip.GzipArchive.open](/zip/python-net/aspose.zip.gzip/gziparchive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## GzipArchive(path, options) {#member-__init__-ba42df61c65028e25d8a}

Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.

```python
def __init__(self, path: str | os.PathLike[str], options: aspose.zip.gzip.GzipLoadOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`options`|`aspose.zip.gzip.GzipLoadOptions`|Options to load the archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`EOFError`|The file is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Data in the file has the wrong signature.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|`OSError`|The file is already open.|

### Remarks

This constructor does not decompress. See [aspose.zip.gzip.GzipArchive.open](/zip/python-net/aspose.zip.gzip/gziparchive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## GzipArchive(path, parse\_header) {#member-__init__-5526c7c4d2eaf566f2b0}

Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.

```python
def __init__(self, path: str | os.PathLike[str], parse_header: bool = False, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive file.|
|`parse_header`|`bool`|Whether to parse stream header to figure out properties, including name. Makes sense for seekable stream only.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`EOFError`|The file is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Data in the file has the wrong signature.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|`OSError`|The file is already open.|

### Remarks

This constructor does not decompress. See [aspose.zip.gzip.GzipArchive.open](/zip/python-net/aspose.zip.gzip/gziparchive/open/#member-open-4ef9083ee407a24c2366) method for decompressing.

## See Also

* module [aspose.zip.gzip](/zip/python-net/aspose.zip.gzip/)
* class [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/)

