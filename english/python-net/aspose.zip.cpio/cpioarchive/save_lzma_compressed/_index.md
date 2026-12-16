---
title: save_lzma_compressed method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 140
url: /python-net/aspose.zip.cpio/cpioarchive/save_lzma_compressed/
---

<a id="member-save_lzma_compressed"></a>

## save\_lzma\_compressed(output, cpio\_format) {#member-save_lzma_compressed-12dab75f9c9c53c3a963}

Saves the archive to the stream with LZMA compression.

```python
def save_lzma_compressed(self, output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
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
|`RuntimeError`|Archive has been closed and cannot be used.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|The stream does not support writing, or the stream is already closed.|

### Remarks

`output` must be writable.

 Important: cpio archive is composed then compressed within this method, its content is kept internally. Beware of memory consumption.

## save\_lzma\_compressed(path, cpio\_format) {#member-save_lzma_compressed-1740a285cd62178f2c44}

Saves the archive to the file by path with lzma compression.

```python
def save_lzma_compressed(self, path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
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
|`ValueError`|`path` is `None`.|
|`FileNotFoundError`|The specified path is invalid, (for example, it is on an unmapped drive).|
|`OSError`|An I/O error occurs.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`PermissionError`|The caller does not have the required permission. -or- `path` specified a read-only file or directory.|

### Remarks

Important: cpio archive is composed then compressed within this method, its content is kept internally. Beware of memory consumption.

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

