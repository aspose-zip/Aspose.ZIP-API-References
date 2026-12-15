---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.shar/shararchive/save/
---

<a id="member-save"></a>

## save(output) {#member-save-63cc3953d29401b0f760}

Saves archive to the stream provided.

```python
def save(self, output: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` is null.|
|`ValueError`|`output` is not writable. - or - `output` is the same stream we extract from.|
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`RuntimeError`|This archive is opened for extraction.|

### Remarks

`output` must be writable.

## save(destination\_file\_name) {#member-save-7a87642dedb88999c864}

Saves archive to a destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|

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
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`RuntimeError`|This archive is opened for extraction.|

### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

## See Also

* module [aspose.zip.shar](/zip/python-net/aspose.zip.shar/)
* class [SharArchive](/zip/python-net/aspose.zip.shar/shararchive/)

