---
title: IsoArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.iso/isoarchive/
---

## IsoArchive class

Represents an ISO archive (ISO 9660).

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The IsoArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-e9247fd4d80e26e6102c"></a>`IsoArchive() -> None`|Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and creates an empty ISO archive for adding new files and directories.|
|[`IsoArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.iso.IsoLoadOptions \| None = None, /) -> None`](#member-__init__-b2fca3499242ce9608f9)|Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and composes an entry list that can be extracted from the archive.|
|[`IsoArchive(path: str \| os.PathLike[str], load_options: aspose.zip.iso.IsoLoadOptions \| None = None, /) -> None`](#member-__init__-7c9f50f954966160565e)|Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and composes an entry list that can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|[`entries (read: typing.Sequence[aspose.zip.iso.IsoEntry])`](#member-entries-00d44445401fb6d066cb)|Gets entries of [IsoEntry](/zip/python-net/aspose.zip.iso/isoentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`create_directory(arg0: str) -> aspose.zip.iso.IsoEntry`](#member-create_directory-7dbaf29fc63f3cbad51f)|Adds a directory to the ISO image.|
|[`create_entry(name: str \| os.PathLike[str], /) -> aspose.zip.iso.IsoEntry`](#member-create_entry-62841a14f9e1d876be8a)|Adds a file to the ISO image.|
|[`create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.iso.IsoEntry`](#member-create_entry-b329c59a2ae20f1081bd)|Adds a file to the ISO image.|
|[`create_entry(name: str, file_path: str \| os.PathLike[str], /) -> aspose.zip.iso.IsoEntry`](#member-create_entry-519d49148c9e36eb3ab8)|Adds a file to the ISO image.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all entries to the specified directory.|
|[`save(stream: typing.BinaryIO, save_options: aspose.zip.iso.IsoSaveOptions \| None = None, /) -> None`](#member-save-7bbfd0e08ffa5f8010a3)|Saves the ISO image to the specified stream.|
|[`save(path: str \| os.PathLike[str], save_options: aspose.zip.iso.IsoSaveOptions \| None = None, /) -> None`](#member-save-b5c2d7de78e1b910c734)|Saves the ISO image to the specified path.|
|<a id="member-__enter__"></a><a id="member-__enter__-56c2659e5bcb817abfd0"></a>`__enter__() -> aspose.zip.iso.IsoArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-b2fca3499242ce9608f9"></a>

### `IsoArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.iso.IsoLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive. It must be seekable.

`load_options` — The options to load archive with.

#### Raises

`ValueError` — `source_stream` is null.

`ValueError` — `source_stream` is not seekable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — `source_stream` is not a valid ISO archive.

`RuntimeError` — Thrown if the source stream has been disposed.

`EOFError` — Thrown when the end of the stream is reached unexpectedly.

`OSError` — An I/O error occurs.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — The stream does not support reading.

#### Remarks

This constructor does not unpack any entry.

<a id="member-__init__-7c9f50f954966160565e"></a>

### `IsoArchive(path: str | os.PathLike[str], load_options: aspose.zip.iso.IsoLoadOptions | None = None, /) -> None`

#### Parameters

`path` — The path to the archive file.

`load_options` — The options to load archive with.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`EOFError` — The file is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

`RuntimeError` — Thrown if the source stream has been disposed.

#### Remarks

This constructor does not unpack any entry.

<a id="member-entries"></a><a id="member-entries-00d44445401fb6d066cb"></a>

### `entries (read: typing.Sequence[aspose.zip.iso.IsoEntry])`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-create_directory"></a><a id="member-create_directory-7dbaf29fc63f3cbad51f"></a>

### `create_directory(arg0: str) -> aspose.zip.iso.IsoEntry`

#### Parameters

`arg0` — Path of the directory in the ISO.

#### Returns

The ISO entry composed.

#### Raises

`RuntimeError` — The archive is opened for extraction.

`ValueError` — `name` is null or empty.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-create_entry"></a><a id="member-create_entry-62841a14f9e1d876be8a"></a>

### `create_entry(name: str | os.PathLike[str], /) -> aspose.zip.iso.IsoEntry`

#### Parameters

`name` — Path of the directory in the ISO.

#### Returns

The ISO entry composed.

#### Raises

`ValueError` — `name` is null or empty.

`RuntimeError` — The archive is opened for extraction.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-create_entry-b329c59a2ae20f1081bd"></a>

### `create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.iso.IsoEntry`

#### Parameters

`name` — Path of the file in the ISO.

`source` — Stream containing the file data.

#### Returns

The ISO entry composed.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — Thrown when an `name` or `source` is null.

`RuntimeError` — The archive is not in editing mode.

<a id="member-create_entry-519d49148c9e36eb3ab8"></a>

### `create_entry(name: str, file_path: str | os.PathLike[str], /) -> aspose.zip.iso.IsoEntry`

#### Parameters

`name` — Path of the file in the ISO.

`file_path` — Path of the file.

#### Returns

The ISO entry composed.

#### Raises

`ValueError` — The `file_path` is null.

`ValueError` — The `file_path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `file_path` is denied.

`OSError` — The specified `file_path` exceeds the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `file_path` contains a colon (:) in the middle of the string.

`OSError` — An I/O error occurred while opening the file.

`RuntimeError` — Archive has been disposed and cannot be used.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`FileNotFoundError` — The file specified in `file_path` was not found.

`RuntimeError` — The archive is not in editing mode.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The directory to extract the entries to.

#### Raises

`RuntimeError` — Thrown when the archive is in editing mode.

`ValueError` — Thrown when the `arg0` is null.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-save"></a><a id="member-save-7bbfd0e08ffa5f8010a3"></a>

### `save(stream: typing.BinaryIO, save_options: aspose.zip.iso.IsoSaveOptions | None = None, /) -> None`

#### Parameters

`stream` — The stream where the ISO image will be saved.

`save_options` — Options to save ISO archive with.

#### Raises

`RuntimeError` — Thrown when the archive is not in editing mode.

`ValueError` — Thrown when the `stream` is null.

`ValueError` — Thrown when the `stream` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used.

`OSError` — An I/O error occurs.

<a id="member-save-b5c2d7de78e1b910c734"></a>

### `save(path: str | os.PathLike[str], save_options: aspose.zip.iso.IsoSaveOptions | None = None, /) -> None`

#### Parameters

`path` — The path where the ISO image will be saved.

`save_options` — Options to save ISO archive with.

#### Raises

`RuntimeError` — Thrown when the archive is not in editing mode.

`ValueError` — Thrown when the `path` is null.

`FileNotFoundError` — Thrown when the specified path is invalid, such as being on an unmapped drive.

`OSError` — Thrown when the file is already open.

`PermissionError` — Thrown when access to the file `path` is denied.

`OSError` — Thrown when the specified `path` exceeds the system-defined maximum length.

`RuntimeError` — Archive has been disposed and cannot be used.

### See Also

* namespace [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* assembly [Aspose.Zip](/zip/python-net/)

