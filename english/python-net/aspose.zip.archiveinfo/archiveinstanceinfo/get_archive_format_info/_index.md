---
title: get_archive_format_info method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip.archiveinfo/archiveinstanceinfo/get_archive_format_info/
---

<a id="member-get_archive_format_info"></a>

## get\_archive\_format\_info(stream) {#member-get_archive_format_info-998289a0a4e7bbfdcdc3}

Gets archive format info.

```python
@staticmethod
def get_archive_format_info(stream: typing.BinaryIO, /) -> aspose.zip.archiveinfo.ArchiveFormatInfo:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The stream of the archive file.|

### Returns

Information about archive format.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`stream` is null.|
|`ValueError`|`stream` is not seekable.|

## get\_archive\_format\_info(file\_name) {#member-get_archive_format_info-81f8ce5545e9bc0f22fe}

Gets archive format info.

```python
@staticmethod
def get_archive_format_info(file_name: str | os.PathLike[str], /) -> aspose.zip.archiveinfo.ArchiveFormatInfo:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str \| os.PathLike[str]`|The filename of the archive file.|

### Returns

Information about archive format.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`file_name` is null.|
|`ValueError`|The `file_name` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `file_name` is denied.|
|`OSError`|The specified `file_name` exceeds the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `file_name` contains a colon (:) in the middle of the string.|
|`OSError`|An I/O error occurred while opening the file.|
|`FileNotFoundError`|The specified path is invalid, (for example, it is on an unmapped drive).|
|`FileNotFoundError`|The file specified was not found.|

## See Also

* module [aspose.zip.archiveinfo](/zip/python-net/aspose.zip.archiveinfo/)
* class [ArchiveInstanceInfo](/zip/python-net/aspose.zip.archiveinfo/archiveinstanceinfo/)

