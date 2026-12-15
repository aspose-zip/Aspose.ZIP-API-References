---
title: open_gzip method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip/comhelper/open_gzip/
---

<a id="member-open_gzip"></a>

## open\_gzip(stream) {#member-open_gzip-e708773f37abc2f8cd16}

Allows a COM application to load a gzip archive from a stream.

```python
def open_gzip(self, stream: typing.BinaryIO, /) -> aspose.zip.gzip.GzipArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|A .NET stream object that contains the archive to load.|

### Returns

A [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) object that represents the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`ValueError`|Thrown when an `stream` is null.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|

## open\_gzip(file\_name) {#member-open_gzip-326d921aed4402f6da53}

Allows a COM application to load a gzip archive from a file.

```python
def open_gzip(self, file_name: str | os.PathLike[str], /) -> aspose.zip.gzip.GzipArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str \| os.PathLike[str]`|Filename of the archive to load.|

### Returns

A [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) object that represents the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`ValueError`|The file name is empty, contains only white spaces, or contains invalid characters.|
|`ValueError`|`file_name` is `null`.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`PermissionError`|Access to `file_name` is denied.|

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ComHelper](/zip/python-net/aspose.zip/comhelper/)

