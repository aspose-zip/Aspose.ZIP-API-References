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
|`format`|[`aspose.zip.tar.TarFormat`](/zip/python-net/aspose.zip.tar/tarformat/) `\| None`|Defines the tar header format. `None` value will be treated as USTar when possible.|
|`settings`|[`aspose.zip.xz.settings.XzArchiveSettings`](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) `\| None`|Set of setting particular xz archive: dictionary size, block size, check type.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` is `None`.|
|`ValueError`|`output` is not writable.|
|`RuntimeError`|Archive has been closed and cannot be used|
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
|`format`|[`aspose.zip.tar.TarFormat`](/zip/python-net/aspose.zip.tar/tarformat/) `\| None`|Defines the tar header format. `None` value will be treated as USTar when possible.|
|`settings`|[`aspose.zip.xz.settings.XzArchiveSettings`](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) `\| None`|Set of setting particular xz archive: dictionary size, block size, check type.|

### Exceptions
| Exception | Description |
| :- | :- |
|`PermissionError`|The caller does not have the required permission. -or- `path` specified a read-only file or directory.|
|`ValueError`|The path is empty, consists solely of whitespace, or contains invalid characters.|
|`ValueError`|`path` is `None`.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|`FileNotFoundError`|The specified `path` is invalid, (for example, it is on an unmapped drive).|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|`path` is in an invalid format.|
|`RuntimeError`|Archive has been closed and cannot be used|
|`OSError`|An I/O error occurs.|

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

