---
title: open_zip method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip/comhelper/open_zip/
---

<a id="member-open_zip"></a>

## open\_zip(stream) {#member-open_zip-1765d13cd37d07699691}

Allows a COM application to load a ZIP archive from a stream.

```python
def open_zip(self, stream: typing.BinaryIO, /) -> aspose.zip.Archive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|A .NET stream object that contains the archive to load.|

### Returns

A [Archive](/zip/python-net/aspose.zip/archive/) object that represents the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

## open\_zip(file\_name) {#member-open_zip-0520d8b8e0a7d02a2873}

Allows a COM application to load a ZIP archive from a file.

```python
def open_zip(self, file_name: str | os.PathLike[str], /) -> aspose.zip.Archive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str \| os.PathLike[str]`|Filename of the archive to load.|

### Returns

A [Archive](/zip/python-net/aspose.zip/archive/) object that represents the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|`ValueError`|The file name is empty, contains only white spaces, or contains invalid characters.|
|`ValueError`|`file_name` is `null`.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`FileNotFoundError`|The file is not found.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`PermissionError`|Access to `file_name` is denied.|

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ComHelper](/zip/python-net/aspose.zip/comhelper/)

