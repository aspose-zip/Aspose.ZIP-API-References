---
title: CpioEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.cpio/cpioentry/
---

## CpioEntry class

Represents single file within cpio archive.

**Inheritance:** [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The CpioEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-is_directory"></a><a id="member-is_directory-926d2d7b03c65cc88e2c"></a>`is_directory (read: bool)`|Gets a value indicating whether the entry represents a directory.|
|<a id="member-last_write_time_utc"></a><a id="member-last_write_time_utc-99102d837f81ae4d348f"></a>`last_write_time_utc (read: datetime.datetime)`|Gets the last write time.|
|<a id="member-length"></a><a id="member-length-197818f9d3b6fe064688"></a>`length (read: int)`|Gets the length of the entry in bytes.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry within the archive.|
|<a id="member-parent"></a><a id="member-parent-e363049d4888ba26447c"></a>`parent (read: aspose.zip.cpio.CpioArchive)`|Gets the archive the entry belongs to.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`open() -> typing.BinaryIO`](#member-open-4ef9083ee407a24c2366)|Opens the entry for extraction and provides a stream with entry content.|
|<a id="member-__repr__"></a><a id="member-__repr__-614fd5bd7cb9c982df40"></a>`__repr__() -> str`|Returns a string representation of the object.|

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`ValueError` — `destination` does not support writing.

`RuntimeError` — Thrown if the source stream has been disposed.

`OSError` — An I/O error occurred.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

The file info of a composed file.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`RuntimeError` — Thrown if the source stream has been disposed.

<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>

### `open() -> typing.BinaryIO`

#### Returns

The stream that represents the contents of the entry.

#### Raises

`RuntimeError` — Thrown if the source stream has been disposed.

`OSError` — An I/O error occurs.

`RuntimeError` — This entry is created to make an archive but not to be read.

#### Remarks

Read from the stream to get the original content of a file. See examples section.

### See Also

* namespace [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* assembly [Aspose.Zip](/zip/python-net/)

