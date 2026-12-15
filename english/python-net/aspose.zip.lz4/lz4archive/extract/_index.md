---
title: extract method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.lz4/lz4archive/extract/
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
|`ValueError`|`destination` does not support writing.|
|`EOFError`|Source stream is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong bytes found while decoding.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|This LZ4 version is not supported.|
|`RuntimeError`|The archive is prepared for composition.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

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
|`EOFError`|Source stream is too short.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong bytes found while decoding.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|This LZ4 version is not supported.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.|
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`RuntimeError`|The archive is prepared for composition.|

## See Also

* module [aspose.zip.lz4](/zip/python-net/aspose.zip.lz4/)
* class [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/)

