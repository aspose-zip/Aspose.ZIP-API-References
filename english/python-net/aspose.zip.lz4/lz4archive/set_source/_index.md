---
title: set_source method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip.lz4/lz4archive/set_source/
---

<a id="member-set_source"></a>

## set\_source(tar\_archive, format) {#member-set_source-1d814dd30180879896e8}

Sets the content to be compressed within the archive.

```python
def set_source(self, tar_archive: aspose.zip.tar.TarArchive, format: aspose.zip.tar.TarFormat = aspose.zip.tar.TarFormat.US_TAR, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`tar_archive`|`aspose.zip.tar.TarArchive`|Tar archive to be compressed.|
|`format`|`aspose.zip.tar.TarFormat`|Defines tar header format.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|
|`RuntimeError`|This archive is prepared for extraction.|

### Remarks

Use this method to compose joint tar.lz4 archive.

## set\_source(source) {#member-set_source-1820724610f8e597102b}

Sets the content to be compressed within the archive.

```python
def set_source(self, source: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source`|`typing.BinaryIO`|The input stream for the archive.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive is prepared for extraction.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

## set\_source(path) {#member-set_source-37834c71ad3448bd12a2}

Sets the content to be compressed within the archive.

```python
def set_source(self, path: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|Path to file to be compressed.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is null.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`RuntimeError`|This archive is prepared for extraction.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

## See Also

* module [aspose.zip.lz4](/zip/python-net/aspose.zip.lz4/)
* class [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/)

