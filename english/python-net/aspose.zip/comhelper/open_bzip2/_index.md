---
title: open_bzip2 method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip/comhelper/open_bzip2/
---

<a id="member-open_bzip2"></a>

## open\_bzip2(stream) {#member-open_bzip2-f3ada60205b5a336f8aa}

Allows a COM application to load a bzip2 archive from a stream.

```python
def open_bzip2(self, stream: typing.BinaryIO, /) -> aspose.zip.bzip2.Bzip2Archive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|A .NET stream object that contains the archive to load.|

### Returns

A [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) object that represents the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong signature bytes.|

## open\_bzip2(file\_name) {#member-open_bzip2-57be822de3fe7e4420a5}

Allows a COM application to load a bzip2 archive from a file.

```python
def open_bzip2(self, file_name: str | os.PathLike[str], /) -> aspose.zip.bzip2.Bzip2Archive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str \| os.PathLike[str]`|Filename of the archive to load.|

### Returns

A [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) object that represents the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`ValueError`|The file name is empty, contains only white spaces, or contains invalid characters.|
|`ValueError`|`file_name` is `null`.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong signature bytes.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`PermissionError`|Access to `file_name` is denied.|

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ComHelper](/zip/python-net/aspose.zip/comhelper/)

