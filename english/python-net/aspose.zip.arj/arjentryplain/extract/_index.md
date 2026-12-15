---
title: extract method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip.arj/arjentryplain/extract/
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
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Checksum mismatch for headers or data. - or - Archive is corrupted.|
|`NotImplementedError`|Entry compressed with method 4.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.|
|`RuntimeError`|Thrown if the archive has been disposed.|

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

The file info of a composed file.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null or empty.|
|`RuntimeError`|Thrown if the archive has been disposed.|
|`FileNotFoundError`|The file is not found.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Checksum mismatch for headers or data. - or - Archive is corrupted.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`NotImplementedError`|Entry compressed with method 4.|

## See Also

* module [aspose.zip.arj](/zip/python-net/aspose.zip.arj/)
* class [ArjEntryPlain](/zip/python-net/aspose.zip.arj/arjentryplain/)

