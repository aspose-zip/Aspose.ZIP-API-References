---
title: set_source method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 130
url: /python-net/aspose.zip.gzip/gziparchive/set_source/
---

<a id="member-set_source"></a>

## set\_source(tar\_archive) {#member-set_source-c09bcbec730431122507}

Sets the content to be compressed within the archive.

```python
def set_source(self, tar_archive: aspose.zip.tar.TarArchive, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`tar_archive`|`aspose.zip.tar.TarArchive`|Tar archive to be compressed.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

Use this method to compose joint tar.gz archive.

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
|`RuntimeError`|Archive has been disposed and cannot be used.|

## See Also

* module [aspose.zip.gzip](/zip/python-net/aspose.zip.gzip/)
* class [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/)

