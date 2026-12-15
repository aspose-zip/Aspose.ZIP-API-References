---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.bzip2/bzip2archive/save/
---

<a id="member-save"></a>

## save(output\_stream, save\_options) {#member-save-adebc402a99736ed8ab1}

Saves archive to the stream provided.

```python
def save(self, output_stream: typing.BinaryIO, save_options: aspose.zip.bzip2.Bzip2SaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output_stream`|`typing.BinaryIO`|Destination stream.|
|`save_options`|`aspose.zip.bzip2.Bzip2SaveOptions \| None`|Options for saving a bzip2 archive. If not specified, 900 Kb block size would be used.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The source of data to be archived has not been provided.|
|`ValueError`|`output_stream` is not writable.|
|`PermissionError`|File source is read-only or is a directory.|
|`FileNotFoundError`|The specified file source path is invalid, such as being on an unmapped drive.|
|`OSError`|The File source is already open.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

`output_stream` must be writable.

## save(destination\_file\_name, save\_options) {#member-save-328b1328fc19cbb3efbd}

Saves archive to a destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], save_options: aspose.zip.bzip2.Bzip2SaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`save_options`|`aspose.zip.bzip2.Bzip2SaveOptions \| None`|Options for saving a bzip2 archive. If not specified, 900 Kb block size would be used.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination_file_name` is null.|
|`ValueError`|The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `destination_file_name` is denied.|
|`OSError`|The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `destination_file_name` contains a colon (:) in the middle of the string.|
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`RuntimeError`|The source of data to be archived has not been provided.|

## See Also

* module [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* class [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/)

