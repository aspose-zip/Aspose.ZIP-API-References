---
title: save_zstandard method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 170
url: /python-net/aspose.zip.cpio/cpioarchive/save_zstandard/
---

<a id="member-save_zstandard"></a>

## save\_zstandard(output, cpio\_format) {#member-save_zstandard-eb06415ae18a07243a39}

Saves archive to the stream with Zstandard compression.

```python
def save_zstandard(self, output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|
|`cpio_format`|[`aspose.zip.cpio.CpioFormat`](/zip/python-net/aspose.zip.cpio/cpioformat/)|Defines cpio header format.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` is `None`.|
|`ValueError`|`output` is not writable.|
|`RuntimeError`|Archive has been closed and cannot be used.|

### Remarks

`output` must be writable.

## save\_zstandard(path, cpio\_format) {#member-save_zstandard-62b7bf36d2f2e2025db2}

Saves archive to the file by path with Zstandard compression.

```python
def save_zstandard(self, path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`cpio_format`|[`aspose.zip.cpio.CpioFormat`](/zip/python-net/aspose.zip.cpio/cpioformat/)|Defines cpio header format.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been closed and cannot be used.|
|`ValueError`|The path is empty, consists solely of whitespace, or contains invalid characters.|
|`ValueError`|`path` is `None`.|
|`FileNotFoundError`|The specified path is invalid, (for example, it is on an unmapped drive).|
|`OSError`|An I/O error occurs.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`PermissionError`|The caller does not have the required permission. -or- `path` specified a read-only file or directory.|

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

