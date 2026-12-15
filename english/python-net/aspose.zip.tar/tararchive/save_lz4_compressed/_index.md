---
title: save_lz4_compressed method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 200
url: /python-net/aspose.zip.tar/tararchive/save_lz4_compressed/
---

<a id="member-save_lz4_compressed"></a>

## save\_lz4\_compressed(output, format) {#member-save_lz4_compressed-36f8386f6aac314db3b8}

Saves archive to the stream with LZ4 compression.

```python
def save_lz4_compressed(self, output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|
|`format`|`aspose.zip.tar.TarFormat \| None`|Defines the tar header format. Null value will be treated as USTar when possible.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` is null.|
|`ValueError`|`output` is not writable.|
|`RuntimeError`|Archive has been disposed and cannot be used|
|`OSError`|An I/O error occurs.|

### Remarks

`output` must be writable.

## save\_lz4\_compressed(path, format) {#member-save_lz4_compressed-3a31b4469ebc56b5be70}

Saves archive to the file by path with LZ4 compression.

```python
def save_lz4_compressed(self, path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`format`|`aspose.zip.tar.TarFormat \| None`|Defines the tar header format. Null value will be treated as USTar when possible.|

### Exceptions
| Exception | Description |
| :- | :- |
|`PermissionError`|The caller does not have the required permission. -or- `path` specified a read-only file or directory.|
|`ValueError`|`path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by InvalidPathChars.|
|`ValueError`|`path` is null.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|`FileNotFoundError`|The specified `path` is invalid, (for example, it is on an unmapped drive).|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|`path` is in an invalid format.|
|`RuntimeError`|Archive has been disposed and cannot be used|
|`OSError`|An I/O error occurs.|

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

