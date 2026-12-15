---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip.apple/applearchive/save/
---

<a id="member-save"></a>

## save(output) {#member-save-63cc3953d29401b0f760}

Saves archive to the stream provided.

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
|`RuntimeError`|The archive has been disposed.|
|`ValueError`|`output` is `null`.|
|`ValueError`|`output` is not writable.|
|`ValueError`|Configured LZ4 or Zlib block size is not positive.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|Compression settings are missing or unsupported, direct composition uses a non-seekable stream, or entry/archive size exceeds current Apple Archive limits.|

### Remarks

`output` must be writable. Some compression settings, such as LZ4, also require a seekable stream.

## save(destination\_file\_name) {#member-save-7a87642dedb88999c864}

Saves archive to a destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|The path of the archive to be created.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive has been disposed.|
|`ValueError`|`destination_file_name` is invalid.|
|`ValueError`|`destination_file_name` is `null`.|
|`ValueError`|Configured LZ4 or Zlib block size is not positive.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|Compression settings are missing or unsupported, direct composition uses a non-seekable stream, or entry/archive size exceeds current Apple Archive limits.|

## See Also

* module [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* class [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/)

