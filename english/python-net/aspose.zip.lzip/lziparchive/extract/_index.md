---
title: extract method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.lzip/lziparchive/extract/
---

<a id="member-extract"></a>

## extract(path) {#member-extract-4408f462fcbd2927374e}

Extracts the entry to the filesystem by the path provided.

```python
def extract(self, path: str | os.PathLike[str], /) -> pathlib.Path:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to destination file. If the file already exists, it will be overwritten.|

### Returns

System.IO.FileInfo instance containing extracted data.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|

## extract(destination) {#member-extract-c3b66a25d8420f078968}

Extracts lzip archive to a stream.

```python
def extract(self, destination: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination`|`typing.BinaryIO`|Stream for storing decompressed data.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`RuntimeError`|Archive headers and service information were not read.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Error in data in header or checksum.|
|`ValueError`|Destination stream is null.|
|`ValueError`|Destination stream does not support writing.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.|

## See Also

* module [aspose.zip.lzip](/zip/python-net/aspose.zip.lzip/)
* class [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/)

