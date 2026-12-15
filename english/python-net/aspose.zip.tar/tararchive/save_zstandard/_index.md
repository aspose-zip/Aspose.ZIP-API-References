---
title: save_zstandard method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 250
url: /python-net/aspose.zip.tar/tararchive/save_zstandard/
---

<a id="member-save_zstandard"></a>

## save\_zstandard(output, format) {#member-save_zstandard-1087beeff3ee5b9d7711}

Saves archive to the stream with Zstandard compression.

```python
def save_zstandard(self, output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None:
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

## save\_zstandard(path, format) {#member-save_zstandard-5ce8c5006c709c7d4ce5}

Saves archive to the file by path with Zstandard compression.

```python
def save_zstandard(self, path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None:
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

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

