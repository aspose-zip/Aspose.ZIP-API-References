---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.cpio/cpioarchive/save/
---

<a id="member-save"></a>

## save(output, cpio\_format) {#member-save-695920d384ce5e744f4e}

Saves archive to the stream provided.

```python
def save(self, output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|
|`cpio_format`|`aspose.zip.cpio.CpioFormat`|Defines cpio header format.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` is null.|
|`ValueError`|`output` is not writable. - or - `output` is the same stream we extract from. - OR - It is impossible to save archive in `cpio_format` due to format restrictions.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

`output` must be writable.

## save(destination\_file\_name, cpio\_format) {#member-save-e8406db0ee50cab88d6c}

Saves archive to a destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`cpio_format`|`aspose.zip.cpio.CpioFormat`|Defines cpio header format.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination_file_name` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.|
|`ValueError`|`destination_file_name` is null.|
|`OSError`|The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|`FileNotFoundError`|The specified `destination_file_name` is invalid, (for example, it is on an unmapped drive).|
|`OSError`|An I/O error occurred while opening the file.|
|`PermissionError`|`destination_file_name`Specified a file is read-only and access is not Read.-or- path specified a directory.-or- The caller does not have the required permission.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|`destination_file_name` is in an invalid format.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

