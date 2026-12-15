---
title: create_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.iso/isoarchive/create_entry/
---

<a id="member-create_entry"></a>

## create\_entry(name) {#member-create_entry-62841a14f9e1d876be8a}

Adds a file to the ISO image.

```python
def create_entry(self, name: str | os.PathLike[str], /) -> aspose.zip.iso.IsoEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str \| os.PathLike[str]`|Path of the directory in the ISO.|

### Returns

The ISO entry composed.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`name` is null or empty.|
|`RuntimeError`|The archive is opened for extraction.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

## create\_entry(name, source) {#member-create_entry-b329c59a2ae20f1081bd}

Adds a file to the ISO image.

```python
def create_entry(self, name: str, source: typing.BinaryIO, /) -> aspose.zip.iso.IsoEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|Path of the file in the ISO.|
|`source`|`typing.BinaryIO`|Stream containing the file data.|

### Returns

The ISO entry composed.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`ValueError`|Thrown when an `name` or `source` is null.|
|`RuntimeError`|The archive is not in editing mode.|

## create\_entry(name, file\_path) {#member-create_entry-519d49148c9e36eb3ab8}

Adds a file to the ISO image.

```python
def create_entry(self, name: str, file_path: str | os.PathLike[str], /) -> aspose.zip.iso.IsoEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|Path of the file in the ISO.|
|`file_path`|`str \| os.PathLike[str]`|Path of the file.|

### Returns

The ISO entry composed.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|The `file_path` is null.|
|`ValueError`|The `file_path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `file_path` is denied.|
|`OSError`|The specified `file_path` exceeds the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `file_path` contains a colon (:) in the middle of the string.|
|`OSError`|An I/O error occurred while opening the file.|
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`FileNotFoundError`|The specified path is invalid, (for example, it is on an unmapped drive).|
|`FileNotFoundError`|The file specified in `file_path` was not found.|
|`RuntimeError`|The archive is not in editing mode.|

## See Also

* module [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* class [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/)

