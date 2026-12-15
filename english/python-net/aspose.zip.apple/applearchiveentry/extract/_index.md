---
title: extract method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip.apple/applearchiveentry/extract/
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
|`ValueError`|`destination` is `null`.|
|`ValueError`|`destination` does not support writing.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The checksum or digest stored for the entry does not match the extracted data.|
|`RuntimeError`|The entry belongs to an archive prepared for composition, or the entry data cannot be opened from a non-seekable archive stream.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|The entry belongs to a solid Apple Archive or uses an unsupported compression method.|
|`RuntimeError`|The source stream has been disposed.|
|`OSError`|An I/O error occurs.|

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
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The checksum or digest stored for the entry does not match the extracted data.|
|`RuntimeError`|The entry belongs to an archive prepared for composition, or the entry data cannot be opened from a non-seekable archive stream.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|The entry belongs to a solid Apple Archive or uses an unsupported compression method.|
|`RuntimeError`|The source stream has been disposed.|
|`OSError`|An I/O error occurs.|

## See Also

* module [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* class [AppleArchiveEntry](/zip/python-net/aspose.zip.apple/applearchiveentry/)

