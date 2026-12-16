---
title: get_archive method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip/archivefactory/get_archive/
---

<a id="member-get_archive"></a>

## get\_archive(stream) {#member-get_archive-b05712bca87f77dd65f9}

Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of archive specified by the given stream.

```python
@staticmethod
def get_archive(stream: typing.BinaryIO, /) -> aspose.zip.IArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The stream containing the archive data. It must be seekable.|

### Returns

An [IArchive](/zip/python-net/aspose.zip/iarchive/) object representing the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`stream` is not seekable.|
|`ValueError`|`stream` is `None`.|

## get\_archive(stream, password) {#member-get_archive-376592b0ca719f9fced3}

Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of encrypted archive specified by the given stream.

```python
@staticmethod
def get_archive(stream: typing.BinaryIO, password: str, /) -> aspose.zip.IArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The stream containing the archive data. It must be seekable.|
|`password`|`str`|Password to decrypt an encrypted archive.|

### Returns

An [IArchive](/zip/python-net/aspose.zip/iarchive/) object representing the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`stream` is not seekable.|
|`ValueError`|`stream` is `None`.|

## get\_archive(path) {#member-get_archive-d64dec5aab7376c7fa97}

Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of archive specified by the given path.

```python
@staticmethod
def get_archive(path: str | os.PathLike[str], /) -> aspose.zip.IArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path to the archive to be analyzed.|

### Returns

An [IArchive](/zip/python-net/aspose.zip/iarchive/) object representing the archive.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`FileNotFoundError`|The specified path is invalid, (for example, it is on an unmapped drive).|
|`FileNotFoundError`|The file specified in `path` was not found.|
|`OSError`|An I/O error occurred while opening the file.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`PermissionError`|`path` specified a directory. -or- The caller does not have the required permission.|

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ArchiveFactory](/zip/python-net/aspose.zip/archivefactory/)

