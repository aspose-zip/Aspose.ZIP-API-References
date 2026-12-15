---
title: create_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.cpio/cpioarchive/create_entry/
---

<a id="member-create_entry"></a>

## create\_entry(name, source) {#member-create_entry-911a0ce445885418e9c7}

Create a single entry within the archive.

```python
def create_entry(self, name: str, source: typing.BinaryIO, /) -> aspose.zip.cpio.CpioEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source`|`typing.BinaryIO`|The input stream for the entry.|

### Returns

Cpio entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`name` is null.`source` is null.|
|`ValueError`|`name` is empty.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

## create\_entry(name, source\_path, open\_immediately) {#member-create_entry-83779f23bc5e2ec9c51e}

Create a single entry within the archive.

```python
def create_entry(self, name: str, source_path: str | os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.cpio.CpioEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source_path`|`str \| os.PathLike[str]`|Path to file to be compressed.|
|`open_immediately`|`bool`|True, if open the file immediately, otherwise open the file on archive saving.|

### Returns

Cpio entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_path` is null.|
|`ValueError`|The `source_path` is empty, contains only white spaces, or contains invalid characters. - or - File name, as a part of `name`, exceeds 100 symbols.|
|`PermissionError`|Access to file `source_path` is denied.|
|`OSError`|The specified `source_path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. - or - `name` is too long for cpio.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `source_path` contains a colon (:) in the middle of the string.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

The entry name is solely set within `name` parameter. The file name provided in `source_path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is disposed.

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

