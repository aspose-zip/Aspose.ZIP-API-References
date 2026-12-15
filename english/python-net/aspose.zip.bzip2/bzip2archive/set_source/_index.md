---
title: set_source method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip.bzip2/bzip2archive/set_source/
---

<a id="member-set_source"></a>

## set\_source(cpio\_archive, format) {#member-set_source-461c321dcc898427ea86}

Sets the content to be compressed within the archive.

```python
def set_source(self, cpio_archive: aspose.zip.cpio.CpioArchive, format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`cpio_archive`|`aspose.zip.cpio.CpioArchive`|Cpio archive to be compressed.|
|`format`|`aspose.zip.cpio.CpioFormat`|Defines cpio header format.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

Use this method to compose joint cpio.bz2 archive.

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

### Remarks

Use this method to compose joint tar.bz2 archive.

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

* module [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* class [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/)

