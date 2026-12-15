---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 180
url: /python-net/aspose.zip.tar/tararchive/save/
---

<a id="member-save"></a>

## save(output, format) {#member-save-420d408a72bb440e4122}

Saves archive to the stream provided.

```python
def save(self, output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None:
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
|`ValueError`|`output` is not writable. - or - `output` is the same stream we extract from. Archive has been disposed and cannot be used - OR - It is impossible to save archive in `format` due to format restrictions.|

### Remarks

`output` must be writable.

## save(destination\_file\_name, format) {#member-save-a9be51482de87f800eb9}

Saves archive to a destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`format`|`aspose.zip.tar.TarFormat \| None`|Defines the tar header format. Null value will be treated as USTar when possible.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination_file_name` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.|
|`ValueError`|`destination_file_name` is null.|
|`OSError`|The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|`FileNotFoundError`|The specified `destination_file_name` is invalid, (for example, it is on an unmapped drive).|
|`OSError`|An I/O error occurred while opening the file.|
|`PermissionError`|`destination_file_name` specified a file that is read-only and access is not Read.-or- path specified a directory.-or- The caller does not have the required permission.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|`destination_file_name` is in an invalid format.|
|`FileNotFoundError`|The file is not found.|
|`RuntimeError`|Archive has been disposed and cannot be used|

### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

