---
title: extract method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.zstandard/zstandardarchive/extract/
---

<a id="member-extract"></a>

## extract(destination) {#member-extract-c3b66a25d8420f078968}

Extracts the archive to the stream provided.

```python
def extract(self, destination: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination`|`typing.BinaryIO`|Destination stream. Must be writable.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been closed and cannot be used.|
|`ValueError`|`destination` does not support writing.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|Thrown when the extraction is canceled via the provided cancellation event.|

## extract(path) {#member-extract-4408f462fcbd2927374e}

Extracts the archive to the file by path.

```python
def extract(self, path: str | os.PathLike[str], /) -> pathlib.Path:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to destination file. If the file already exists, it will be overwritten.|

### Returns

Info of an extracted file.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been closed and cannot be used.|
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|Thrown when the extraction is canceled via the provided cancellation event.|

## See Also

* module [aspose.zip.zstandard](/zip/python-net/aspose.zip.zstandard/)
* class [ZstandardArchive](/zip/python-net/aspose.zip.zstandard/zstandardarchive/)

