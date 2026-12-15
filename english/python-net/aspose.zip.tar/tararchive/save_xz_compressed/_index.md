---
title: save_xz_compressed method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 230
url: /python-net/aspose.zip.tar/tararchive/save_xz_compressed/
---

<a id="member-save_xz_compressed"></a>

## save\_xz\_compressed(output, format, settings) {#member-save_xz_compressed-f08732184ff87ad82317}

Saves archive to the stream with xz compression.

```python
def save_xz_compressed(self, output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|
|`format`|`aspose.zip.tar.TarFormat \| None`|Defines the tar header format. Null value will be treated as USTar when possible.|
|`settings`|`aspose.zip.xz.settings.XzArchiveSettings \| None`|Set of setting particular xz archive: dictionary size, block size, check type.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` is null.|
|`ValueError`|`output` is not writable.|
|`RuntimeError`|Archive has been disposed and cannot be used|
|`OSError`|An I/O error occurs.|

### Remarks

`output`The stream must be writable.

## save\_xz\_compressed(path, format, settings) {#member-save_xz_compressed-2f393df2f1b3526fa86f}

Saves archive to the path by path with xz compression.

```python
def save_xz_compressed(self, path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`format`|`aspose.zip.tar.TarFormat \| None`|Defines the tar header format. Null value will be treated as USTar when possible.|
|`settings`|`aspose.zip.xz.settings.XzArchiveSettings \| None`|Set of setting particular xz archive: dictionary size, block size, check type.|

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

