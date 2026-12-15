---
title: create_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.tar/tararchive/create_entry/
---

<a id="member-create_entry"></a>

## create\_entry(name, source, file\_info) {#member-create_entry-fb73e01ab17c0c20009d}

Create a single entry within the archive.

```python
def create_entry(self, name: str, source: typing.BinaryIO, file_info: str | os.PathLike[str] | None = None, /) -> aspose.zip.tar.TarEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source`|`typing.BinaryIO`|The input stream for the entry.|
|`file_info`|`str \| os.PathLike[str] \| None`|The metadata of file or folder to be compressed.|

### Returns

Tar entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`OSError`|`name` is too long for tar as of IEEE 1003.1-1998 standard.|
|`ValueError`|File name, as a part of `name`, exceeds 100 symbols.|
|`RuntimeError`|Archive has been disposed and cannot be used|

### Remarks

The entry name is solely set within `name` parameter. The file name provided in `file_info` parameter does not affect the entry name.

 

`file_info` can refer to System.IO.DirectoryInfo if the entry is directory.

## create\_entry(name, path, open\_immediately) {#member-create_entry-93cb0dc9fada32c0b273}

Create a single entry within the archive.

```python
def create_entry(self, name: str, path: str | os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.tar.TarEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`path`|`str \| os.PathLike[str]`|Path to file to be compressed.|
|`open_immediately`|`bool`|True, if open the file immediately, otherwise open the file on archive saving.|

### Returns

Tar entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters. - or - File name, as a part of `name`, exceeds 100 symbols.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. - or - `name` is too long for tar as of IEEE 1003.1-1998 standard.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`RuntimeError`|Archive has been disposed and cannot be used|

### Remarks

The entry name is solely set within `name` parameter. The file name provided in `path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is disposed.

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

