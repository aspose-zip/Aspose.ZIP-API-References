---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.cab/cabarchive/save/
---

<a id="member-save"></a>

## save(output\_stream, save\_options) {#member-save-ace7095c49979ee45ec5}

Saves archive to the stream provided.

```python
def save(self, output_stream: typing.BinaryIO, save_options: aspose.zip.cab.CabSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output_stream`|`typing.BinaryIO`|Destination stream.|
|`save_options`|`aspose.zip.cab.CabSaveOptions \| None`|Options for archive saving.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output_stream` is not writable and seekable.|
|`RuntimeError`|The archive is disposed.|
|`RuntimeError`|The archive is prepared for extraction and cannot be saved.|

### Remarks

`output_stream` must be writable.

## save(destination\_file\_name, save\_options) {#member-save-241644d886f2d32cd2d1}

Saves archive to the destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], save_options: aspose.zip.cab.CabSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`save_options`|`aspose.zip.cab.CabSaveOptions \| None`|Options for archive saving.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination_file_name` is null.|
|`ValueError`|The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `destination_file_name` is denied.|
|`OSError`|The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `destination_file_name` contains a colon (:) in the middle of the string.|
|`FileNotFoundError`|The file is not found.|
|`RuntimeError`|The archive is opened for extraction.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

## See Also

* module [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* class [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/)

