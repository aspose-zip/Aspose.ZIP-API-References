---
title: CabEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.cab/cabentry/
---

## CabEntry class

Represents a single file within CAB archive.

**Inheritance:** [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The CabEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-length"></a><a id="member-length-197818f9d3b6fe064688"></a>`length (read: int)`|Gets the length of the entry in bytes.|
|<a id="member-modification_time"></a><a id="member-modification_time-0b625b00e398e56dcf70"></a>`modification_time (read: datetime.datetime)`|Gets last modified date and time.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry within the archive.|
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

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — Stream initialization failed due to wrong data.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — The entry belongs to an archive prepared for composition.

`RuntimeError` — Thrown if the source stream has been disposed.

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

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.Stream initialization failed due to wrong data.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — The entry belongs to an archive prepared for composition.

`RuntimeError` — Thrown if the source stream has been disposed.

<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>

### `open() -> typing.BinaryIO`

#### Returns

The stream that represents the contents of the entry.

#### Raises

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — Stream initialization failed due to wrong data.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`RuntimeError` — The entry belongs to an archive prepared for composition.

`RuntimeError` — Thrown if the source has been disposed.

`OSError` — An I/O error occurs.

#### Remarks

Read from the stream to get the original content of a file. See examples section.

### See Also

* namespace [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* assembly [Aspose.Zip](/zip/python-net/)

