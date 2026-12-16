---
title: compress_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip/archivefactory/compress_directory/
---

<a id="member-compress_directory"></a>

## ArchiveFactory.compress\_directory method {#member-compress_directory-c46b157ea477cb8c3c73}

Compresses the specified directory into an archive file using the provided archive format.

```python
@staticmethod
def compress_directory(arg0: str | os.PathLike[str], arg1: str, arg2: aspose.zip.archiveinfo.ArchiveFormat) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`str \| os.PathLike[str]`|The path to the directory that will be compressed.|
|`arg1`|`str`|Destination file name.|
|`arg2`|[`aspose.zip.archiveinfo.ArchiveFormat`](/zip/python-net/aspose.zip.archiveinfo/archiveformat/)|The format of the archive to create (e.g., zip, rar, tar, etc.).|

### Exceptions
| Exception | Description |
| :- | :- |
|`FileNotFoundError`|Thrown if the directory specified by `arg0` does not exist.|
|`ValueError`|Thrown if `arg0` is `None` or an empty string.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|Thrown if the specified `arg2` is not supported or recognized.|
|`ValueError`|`arg0` is `None`.|

### Remarks

This method will create an archive file at the location specified by the `arg0` parameter. The name of the archive file will typically be the directory name followed by the appropriate file extension based on the `arg2`. The directory itself is not modified or deleted.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ArchiveFactory](/zip/python-net/aspose.zip/archivefactory/)

