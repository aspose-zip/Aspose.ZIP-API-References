---
title: save_z_compressed method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 160
url: /python-net/aspose.zip.cpio/cpioarchive/save_z_compressed/
---

<a id="member-save_z_compressed"></a>

## save\_z\_compressed(output, cpio\_format) {#member-save_z_compressed-c70ac44d7ea4a5714532}

Saves archive to the stream with Z compression.

```python
def save_z_compressed(self, output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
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

## save\_z\_compressed(path, cpio\_format) {#member-save_z_compressed-f4b32b331734ef2a0f14}

Saves archive to the path by path with Z compression.

```python
def save_z_compressed(self, path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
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

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

