---
title: open_rar method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip/comhelper/open_rar/
---

<a id="member-open_rar"></a>

## open\_rar(stream) {#member-open_rar-3d2b57e543bd1e3a9516}

Allows a COM application to load a rar archive from a stream.

```python
def open_rar(self, stream: typing.BinaryIO, /) -> aspose.zip.rar.RarArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|A .NET stream object that contains the archive to load.|

### Returns

A [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) object that represents the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Thrown when the data is invalid or corrupted.|

## open\_rar(file\_name) {#member-open_rar-e11b42a1e5a1ca03c722}

Allows a COM application to load a rar archive from a file.

```python
def open_rar(self, file_name: str | os.PathLike[str], /) -> aspose.zip.rar.RarArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str \| os.PathLike[str]`|Filename of the archive to load.|

### Returns

A [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) object that represents the archive.

### Exceptions
| Exception | Description |
| :- | :- |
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

