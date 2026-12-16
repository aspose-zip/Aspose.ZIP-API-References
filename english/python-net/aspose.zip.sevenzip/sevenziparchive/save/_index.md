---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.sevenzip/sevenziparchive/save/
---

<a id="member-save"></a>

## save(output, save\_options) {#member-save-c51502cba5253e9309d8}

Saves 7z archive to the stream provided.

```python
def save(self, output: typing.BinaryIO, save_options: aspose.zip.saving.SevenZipArchiveSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|
|`save_options`|[`aspose.zip.saving.SevenZipArchiveSaveOptions`](/zip/python-net/aspose.zip.saving/sevenziparchivesaveoptions/) `\| None`|Options for archive saving.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` does not support seeking.|
|`ValueError`|`output` is `None`.|
|`RuntimeError`|Encoder failed to compress data.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

### Remarks

`output` must be seekable.

## save(destination\_file\_name, save\_options) {#member-save-15dc4d358eee698074c3}

Saves archive to a destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], save_options: aspose.zip.saving.SevenZipArchiveSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`save_options`|[`aspose.zip.saving.SevenZipArchiveSaveOptions`](/zip/python-net/aspose.zip.saving/sevenziparchivesaveoptions/) `\| None`|Options for archive saving.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination_file_name` is `None`.|
|`ValueError`|The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `destination_file_name` is denied.|
|`OSError`|The specified `destination_file_name`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `destination_file_name` contains a colon (:) in the middle of the string.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`RuntimeError`|Encoder failed to compress data.|

### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

## See Also

* module [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* class [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/)

