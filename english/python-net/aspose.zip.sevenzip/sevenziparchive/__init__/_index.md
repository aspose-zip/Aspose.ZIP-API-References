---
title: SevenZipArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.sevenzip/sevenziparchive/__init__/
---

<a id="member-__init__"></a>

## SevenZipArchive(new\_entry\_settings) {#member-__init__-566350052d7266e5fd7b}

Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class with optional settings for its entries.

```python
def __init__(self, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`new_entry_settings`|`aspose.zip.saving.SevenZipEntrySettings \| None`|Compression and encryption settings used for newly added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) items. If not specified, LZMA compression without encryption would be used.|

## SevenZipArchive(source\_stream, options) {#member-__init__-37ca0489c330b481549b}

Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, options: aspose.zip.sevenzip.SevenZipLoadOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`options`|`aspose.zip.sevenzip.SevenZipLoadOptions`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is not seekable.|
|`ValueError`|`source_stream` is null.|
|`NotImplementedError`|The archive contains more than one coder. Now only LZMA compression supported.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown if the source stream has been disposed.|
|`OSError`|An I/O error occurs.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.sevenzip.SevenZipArchive.extract\_to\_directory](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/extract_to_directory/#member-extract_to_directory-10485c7a6e2bb0aff32b) method for decompressing.

## SevenZipArchive(source\_stream, password) {#member-__init__-6701406713533bb3c06a}

Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, password: str | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`password`|`str \| None`|Optional password for decryption. If file names are encrypted, it must be present.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is not seekable.|
|`ValueError`|`source_stream` is null.|
|`NotImplementedError`|The archive contains more than one coder. Now only LZMA compression supported.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Thrown if the source stream has been disposed.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.sevenzip.SevenZipArchive.extract\_to\_directory](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/extract_to_directory/#member-extract_to_directory-10485c7a6e2bb0aff32b) method for decompressing.

## SevenZipArchive(path, options) {#member-__init__-8b738a5bff5ecfeb7075}

Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], options: aspose.zip.sevenzip.SevenZipLoadOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The fully qualified or the relative path to the archive file.|
|`options`|`aspose.zip.sevenzip.SevenZipLoadOptions`|Options to load existing archive with.|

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

This constructor does not decompress any entry. See [aspose.zip.sevenzip.SevenZipArchive.extract\_to\_directory](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/extract_to_directory/#member-extract_to_directory-10485c7a6e2bb0aff32b) method for decompressing.

## SevenZipArchive(path, password) {#member-__init__-b84a727a994dfe163834}

Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], password: str | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The fully qualified or the relative path to the archive file.|
|`password`|`str \| None`|Optional password for decryption. If file names are encrypted, it must be present.|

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

This constructor does not decompress any entry. See [aspose.zip.sevenzip.SevenZipArchive.extract\_to\_directory](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/extract_to_directory/#member-extract_to_directory-10485c7a6e2bb0aff32b) method for decompressing.

## SevenZipArchive(parts, password) {#member-__init__-a3bbc8492999d5029d87}

Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class from multi-volume 7z archive and composes an entry list can be extracted from the archive.

```python
def __init__(self, parts: typing.Sequence[str], password: str | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`parts`|`typing.Sequence[str]`|Paths to each segment of multi-volume 7z archive respecting order|
|`password`|`str \| None`|Optional password for decryption. If file names are encrypted, it must be present.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`parts` is null.|
|`ValueError`|`parts` has no entries.The path to a file is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to a file is denied.|
|`OSError`|The specified path to a part, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at a path contains a colon (:) in the middle of the string.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|`OSError`|The file is already open.|

## See Also

* module [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* class [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/)

