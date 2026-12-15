---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.z/zarchive/save/
---

<a id="member-save"></a>

## save(output, settings) {#member-save-da77a7c9e40e00ca653b}

Saves xz archive to the stream provided.

```python
def save(self, output: typing.BinaryIO, settings: aspose.zip.z.ZArchiveSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|
|`settings`|`aspose.zip.z.ZArchiveSaveOptions \| None`|Optional settings for archive composition.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`ValueError`|`output` does not support seeking.|
|`ValueError`|`output` is null.|

### Remarks

`output` must be seekable.

## save(destination\_file\_name, settings) {#member-save-44355e5776b4fcee8a05}

Saves Z archive to the destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], settings: aspose.zip.z.ZArchiveSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|+The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`settings`|`aspose.zip.z.ZArchiveSaveOptions \| None`|Optional settings for archive composition.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`ValueError`|`destination_file_name` is null.|
|`ValueError`|The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `destination_file_name` is denied.|
|`OSError`|The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `destination_file_name` contains a colon (:) in the middle of the string.|
|`OSError`|An I/O error occurred while opening the file.|

## See Also

* module [aspose.zip.z](/zip/python-net/aspose.zip.z/)
* class [ZArchive](/zip/python-net/aspose.zip.z/zarchive/)

