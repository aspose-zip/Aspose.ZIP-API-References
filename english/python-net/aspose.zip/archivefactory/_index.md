---
title: ArchiveFactory
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip/archivefactory/
---

## ArchiveFactory class

Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of archive.

The ArchiveFactory type exposes the following members:

## Own members

### Methods
| Name | Description |
| :- | :- |
|[`static compress_directory(arg0: str \| os.PathLike[str], arg1: str, arg2: aspose.zip.archiveinfo.ArchiveFormat) -> None`](#member-compress_directory-c46b157ea477cb8c3c73)|Compresses the specified directory into an archive file using the provided archive format.|
|[`static get_archive(stream: typing.BinaryIO, /) -> aspose.zip.IArchive`](#member-get_archive-b05712bca87f77dd65f9)|Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of archive specified by the given stream.|
|[`static get_archive(stream: typing.BinaryIO, password: str, /) -> aspose.zip.IArchive`](#member-get_archive-376592b0ca719f9fced3)|Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of encrypted archive specified by the given stream.|
|[`static get_archive(path: str \| os.PathLike[str], /) -> aspose.zip.IArchive`](#member-get_archive-d64dec5aab7376c7fa97)|Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of archive specified by the given path.|

<a id="member-compress_directory"></a><a id="member-compress_directory-c46b157ea477cb8c3c73"></a>

### `static compress_directory(arg0: str | os.PathLike[str], arg1: str, arg2: aspose.zip.archiveinfo.ArchiveFormat) -> None`

#### Parameters

`arg0` — The path to the directory that will be compressed.

`arg1` — Destination file name.

`arg2` — The format of the archive to create (e.g., zip, rar, tar, etc.).

#### Raises

`FileNotFoundError` — Thrown if the directory specified by `arg0` does not exist.

`ValueError` — Thrown if `arg0` is null or an empty string.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — Thrown if the specified `arg2` is not supported or recognized.

`ValueError` — `arg0` is `null`.

#### Remarks

This method will create an archive file at the location specified by the `arg0` parameter. The name of the archive file will typically be the directory name followed by the appropriate file extension based on the `arg2`. The directory itself is not modified or deleted.

<a id="member-get_archive"></a><a id="member-get_archive-b05712bca87f77dd65f9"></a>

### `static get_archive(stream: typing.BinaryIO, /) -> aspose.zip.IArchive`

#### Parameters

`stream` — The stream containing the archive data. It must be seekable.

#### Returns

An [IArchive](/zip/python-net/aspose.zip/iarchive/) object representing the archive.

#### Raises

`ValueError` — `stream` is not seekable.

`ValueError` — `stream` is null.

<a id="member-get_archive-376592b0ca719f9fced3"></a>

### `static get_archive(stream: typing.BinaryIO, password: str, /) -> aspose.zip.IArchive`

#### Parameters

`stream` — The stream containing the archive data. It must be seekable.

`password` — Password to decrypt an encrypted archive.

#### Returns

An [IArchive](/zip/python-net/aspose.zip/iarchive/) object representing the archive.

#### Raises

`ValueError` — `stream` is not seekable.

`ValueError` — `stream` is null.

<a id="member-get_archive-d64dec5aab7376c7fa97"></a>

### `static get_archive(path: str | os.PathLike[str], /) -> aspose.zip.IArchive`

#### Parameters

`path` — The path to the archive to be analyzed.

#### Returns

An [IArchive](/zip/python-net/aspose.zip/iarchive/) object representing the archive.

#### Raises

`ValueError` — `path` is `null`.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`FileNotFoundError` — The file specified in `path` was not found.

`OSError` — An I/O error occurred while opening the file.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — `path` specified a directory. -or- The caller does not have the required permission.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

