---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.lz4/lz4archive/save/
---

<a id="member-save"></a>

## save(output) {#member-save-63cc3953d29401b0f760}

Saves lz4 archive to the stream provided.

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
|`ValueError`|`output` is not writable.|
|`RuntimeError`|The archive is prepared for extraction. - or - Source was not supplied.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the compression is canceled via the provided cancellation token.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

`output` must be seekable.

## save(destination\_file\_name) {#member-save-7a87642dedb88999c864}

Saves archive to the destination file provided.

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
|`ValueError`|`destination_file_name` is null.|
|`ValueError`|The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `destination_file_name` is denied.|
|`OSError`|The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `destination_file_name` contains a colon (:) in the middle of the string.|
|`RuntimeError`|The archive is prepared for extraction.|
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`FileNotFoundError`|The specified path is invalid, (for example, it is on an unmapped drive).|
|`FileNotFoundError`|The file specified in `destination_file_name` was not found.|
|`OSError`|An I/O error occurred while opening the file.|

## See Also

* module [aspose.zip.lz4](/zip/python-net/aspose.zip.lz4/)
* class [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/)

