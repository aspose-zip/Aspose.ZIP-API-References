---
title: XarFileEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.xar/xarfileentry/
---

## XarFileEntry class

Represents file entry within xar archive.

**Inheritance:** [aspose.zip.xar.XarEntry](/zip/python-net/aspose.zip.xar/xarentry/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The XarFileEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-length"></a><a id="member-length-197818f9d3b6fe064688"></a>`length (read: int)`|Gets the length of the entry in bytes.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`open() -> typing.BinaryIO`](#member-open-4ef9083ee407a24c2366)|Opens the entry for extraction and provides a stream with entry content.|
### Events
| Name | Description |
| :- | :- |
|[`compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`](#member-compression_progressed-5d47e225cff8138f8470) ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream compressed.|

## Inherited from [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/)

### Properties
| Name | Description |
| :- | :- |
|[`creation_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.xar/xarentry/#member-creation_time-709dadf49921d2e20db0)|Gets the creation time of the file or directory.|
|[`full_path (read: str)`](/zip/python-net/aspose.zip.xar/xarentry/#member-full_path-acea460cc6934609a1ee)|Gets a full path of the entry within the archive.|
|[`is_directory (read: bool)`](/zip/python-net/aspose.zip.xar/xarentry/#member-is_directory-926d2d7b03c65cc88e2c)|Gets a value indicating whether the entry represents a directory.|
|[`last_access_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.xar/xarentry/#member-last_access_time-cb13dbaffdfce97c291e)|Gets the last access time of the file or directory.|
|[`modification_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.xar/xarentry/#member-modification_time-0b625b00e398e56dcf70)|Gets the modification time of the file or directory.|
|[`name (read: str)`](/zip/python-net/aspose.zip.xar/xarentry/#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry within the archive.|
|[`parent (read: aspose.zip.xar.XarDirectoryEntry)`](/zip/python-net/aspose.zip.xar/xarentry/#member-parent-e02af28d6f2785a807ad)|Gets the parent directory the entry belongs to.|
### Methods
| Name | Description |
| :- | :- |
|[`__repr__() -> str`](/zip/python-net/aspose.zip.xar/xarentry/#member-__repr__-614fd5bd7cb9c982df40)|Returns a string representation of the object.|

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`ValueError` — `destination` does not support writing.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Thrown if the source stream has been disposed.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

The file info of the composed file.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Thrown if the source stream has been disposed.

`FileNotFoundError` — The file is not found.

`OSError` — An I/O error occurred. -or- Another thread may have caused an unexpected change in the position of the operating system's file handle.

<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>

### `open() -> typing.BinaryIO`

#### Returns

The stream that represents the contents of the entry.

#### Raises

`RuntimeError` — Thrown if the source stream has been disposed.

#### Remarks

Read from the stream to get the original content of a file. See examples section.

<a id="member-compression_progressed"></a><a id="member-compression_progressed-5d47e225cff8138f8470"></a>

### `compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`

#### Remarks

Event sender is an [XarFileEntry](/zip/python-net/aspose.zip.xar/xarfileentry/) instance.

### See Also

* namespace [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* assembly [Aspose.Zip](/zip/python-net/)

