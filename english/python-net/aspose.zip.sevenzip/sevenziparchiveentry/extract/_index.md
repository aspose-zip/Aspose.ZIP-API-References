---
title: extract method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.sevenzip/sevenziparchiveentry/extract/
---

<a id="member-extract"></a>

## extract(destination) {#member-extract-c3b66a25d8420f078968}

Extracts the entry to the stream provided.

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
|`ValueError`|`destination` does not support writing.|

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

`pathlib.Path` instance containing extracted data.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|

## extract(destination, password) {#member-extract-a20fb18f6b82c2bbee5a}

Extracts the entry to the stream provided.

```python
def extract(self, destination: typing.BinaryIO, password: str | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination`|`typing.BinaryIO`|Destination stream. Must be writable.|
|`password`|`str \| None`|Optional password for decryption.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination` does not support writing.|
|`RuntimeError`|The archive is not opened for extraction. - or - This entry is a directory.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong data within the entry.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|Thrown when the extraction is canceled via the provided cancellation event.|

## extract(path, password) {#member-extract-bddf154a91afd8821b0d}

Extracts the entry to the filesystem by the path provided.

```python
def extract(self, path: str | os.PathLike[str], password: str | None = None, /) -> pathlib.Path:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to destination file. If the file already exists, it will be overwritten.|
|`password`|`str \| None`|Optional password for decryption.|

### Returns

The file info of a composed file.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The archive is corrupted.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|Thrown when the extraction is canceled via the provided cancellation event.|
|`RuntimeError`|Thrown if the source stream has been closed.|
|`FileNotFoundError`|The file is not found.|

## See Also

* module [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* class [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/)

