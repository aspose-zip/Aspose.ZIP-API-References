---
title: save_xz_compressed method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 150
url: /python-net/aspose.zip.cpio/cpioarchive/save_xz_compressed/
---

<a id="member-save_xz_compressed"></a>

## save\_xz\_compressed(output, cpio\_format, settings) {#member-save_xz_compressed-18d3798a6d49bcdd5b4a}

Saves archive to the stream with xz compression.

```python
def save_xz_compressed(self, output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|
|`cpio_format`|[`aspose.zip.cpio.CpioFormat`](/zip/python-net/aspose.zip.cpio/cpioformat/)|Defines cpio header format.|
|`settings`|[`aspose.zip.xz.settings.XzArchiveSettings`](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) `\| None`|Set of setting particular xz archive: dictionary size, block size, check type.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` is `None`.|
|`ValueError`|`output` is not writable.|
|`RuntimeError`|Archive has been closed and cannot be used.|

### Remarks

`output`The stream must be writable.

## save\_xz\_compressed(path, cpio\_format, settings) {#member-save_xz_compressed-817d422debe2b76f9edd}

Saves archive to the path by path with xz compression.

```python
def save_xz_compressed(self, path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`cpio_format`|[`aspose.zip.cpio.CpioFormat`](/zip/python-net/aspose.zip.cpio/cpioformat/)|Defines cpio header format.|
|`settings`|[`aspose.zip.xz.settings.XzArchiveSettings`](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) `\| None`|Set of setting particular xz archive: dictionary size, block size, check type.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been closed and cannot be used.|
|`ValueError`|`path` is `None`.|
|`OSError`|An I/O error occurs.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

