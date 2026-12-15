---
title: CabArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.cab/cabarchive/
---

## CabArchive class

This class represents a CAB archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The CabArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-28f2a0ee80a34c685e38"></a>`CabArchive(settings: aspose.zip.cab.CabEntrySettings \| None = None, /) -> None`|Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class prepared for compressing.|
|[`CabArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.cab.CabLoadOptions \| None = None, /) -> None`](#member-__init__-920529ab23242bdfbd22)|Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class and composes an entry list can be extracted from the archive.|
|[`CabArchive(path: str \| os.PathLike[str], load_options: aspose.zip.cab.CabLoadOptions \| None = None, /) -> None`](#member-__init__-b7f258651e91cecfd1ad)|Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|[`entries (read: typing.Sequence[aspose.zip.cab.CabEntry])`](#member-entries-b85432512ab7c6d416cf)|Gets entries of [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.cab.CabArchive`](#member-create_entries-8abdf77f3bc2a2a56c18)|Adds to the archive all files recursively from the specified directory path.|
|[`create_entry(name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.cab.CabEntrySettings \| None = None, /) -> aspose.zip.cab.CabEntry`](#member-create_entry-7069280cff33e75c59c6)|Create a single entry within the archive.|
|[`create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.cab.CabEntrySettings \| None = None, /) -> aspose.zip.cab.CabEntry`](#member-create_entry-ffac14ad677cfb0801ca)|Create a single entry within the archive.|
|[`create_entry(name: str, path: str \| os.PathLike[str], new_entry_settings: aspose.zip.cab.CabEntrySettings \| None = None, /) -> aspose.zip.cab.CabEntry`](#member-create_entry-71e2deeefd8c7ece019f)|Create a single entry within the archive.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files in the archive to the directory provided.|
|[`save(output_stream: typing.BinaryIO, save_options: aspose.zip.cab.CabSaveOptions \| None = None, /) -> None`](#member-save-ace7095c49979ee45ec5)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.cab.CabSaveOptions \| None = None, /) -> None`](#member-save-241644d886f2d32cd2d1)|Saves archive to the destination file provided.|
|[`save_split(arg0: str \| os.PathLike[str], arg1: aspose.zip.cab.SplitCabSaveOptions) -> None`](#member-save_split-3198890c72ea7c95fb46)|Saves the archive as a linked set of CAB volumes in the destination directory.|
|<a id="member-__enter__"></a><a id="member-__enter__-cf06f1d7ad8e39059421"></a>`__enter__() -> aspose.zip.cab.CabArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-920529ab23242bdfbd22"></a>

### `CabArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.cab.CabLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive. It must be seekable.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `source_stream` is null.

`ValueError` — `source_stream` is not seekable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — `source_stream` is not valid CAB archive.

`EOFError` — The stream is too short.

`RuntimeError` — Thrown when the stream has been disposed.

`OSError` — An I/O error occurs.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — The stream does not support seeking, such as if the stream is constructed from a pipe or console output.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.cab.CabEntry.open](/zip/python-net/aspose.zip.cab/cabentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-__init__-b7f258651e91cecfd1ad"></a>

### `CabArchive(path: str | os.PathLike[str], load_options: aspose.zip.cab.CabLoadOptions | None = None, /) -> None`

#### Parameters

`path` — The path to the archive file.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`RuntimeError` — Archive has been disposed and cannot be used.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`EOFError` — The file is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The CAB magic number is invalid or header size doesn't match.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.cab.CabEntry.open](/zip/python-net/aspose.zip.cab/cabentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-entries"></a><a id="member-entries-b85432512ab7c6d416cf"></a>

### `entries (read: typing.Sequence[aspose.zip.cab.CabEntry])`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-create_entries"></a><a id="member-create_entries-8abdf77f3bc2a2a56c18"></a>

### `create_entries(source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.cab.CabArchive`

#### Parameters

`source_directory` — Directory path to compress.

`include_root_directory` — Indicates whether to include the root directory name in entry paths.

#### Returns

The current [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) instance.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `source_directory` is null.

`FileNotFoundError` — `source_directory` cannot be found.

`PermissionError` — Access to `source_directory` is denied.

`OSError` — The specified `source_directory` exceeds the system-defined maximum length.

`ValueError` — `source_directory` is empty, contains only white spaces, or contains invalid characters.

`OSError` — An I/O error occurs while accessing `source_directory`.

`RuntimeError` — The archive is prepared for extraction and cannot add entries.

<a id="member-create_entry"></a><a id="member-create_entry-7069280cff33e75c59c6"></a>

### `create_entry(name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.cab.CabEntrySettings | None = None, /) -> aspose.zip.cab.CabEntry`

#### Parameters

`name` — The name of the entry.

`stream_provider` — The method providing input stream for the entry.

`new_entry_settings` — Compression and encryption settings used for added [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/) item.

#### Returns

CAB entry instance.

#### Raises

`RuntimeError` — The archive is instantiated for decompression. - or - The number of files has reached the limit.

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — The `name` is null or empty.

<a id="member-create_entry-ffac14ad677cfb0801ca"></a>

### `create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.cab.CabEntrySettings | None = None, /) -> aspose.zip.cab.CabEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

`new_entry_settings` — Compression and encryption settings used for added [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/) item.

#### Returns

Cab entry instance.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — The archive is prepared for extraction and cannot add entries.

`ValueError` — `name` is null.

<a id="member-create_entry-71e2deeefd8c7ece019f"></a>

### `create_entry(name: str, path: str | os.PathLike[str], new_entry_settings: aspose.zip.cab.CabEntrySettings | None = None, /) -> aspose.zip.cab.CabEntry`

#### Parameters

`name` — The name of the entry.

`path` — The fully qualified name of the new file, or the relative file name to be compressed.

`new_entry_settings` — Compression and encryption settings used for added [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/) item.

#### Returns

Cab entry instance.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — The archive is prepared for extraction and cannot add entries.

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `path` parameter does not affect the entry name.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — path is null

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, a path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — path is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — The archive is prepared for composition and cannot be extracted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-save"></a><a id="member-save-ace7095c49979ee45ec5"></a>

### `save(output_stream: typing.BinaryIO, save_options: aspose.zip.cab.CabSaveOptions | None = None, /) -> None`

#### Parameters

`output_stream` — Destination stream.

`save_options` — Options for archive saving.

#### Raises

`ValueError` — `output_stream` is not writable and seekable.

`RuntimeError` — The archive is disposed.

`RuntimeError` — The archive is prepared for extraction and cannot be saved.

#### Remarks

`output_stream` must be writable.

<a id="member-save-241644d886f2d32cd2d1"></a>

### `save(destination_file_name: str | os.PathLike[str], save_options: aspose.zip.cab.CabSaveOptions | None = None, /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`save_options` — Options for archive saving.

#### Raises

`ValueError` — `destination_file_name` is null.

`ValueError` — The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `destination_file_name` is denied.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `destination_file_name` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`RuntimeError` — The archive is opened for extraction.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

<a id="member-save_split"></a><a id="member-save_split-3198890c72ea7c95fb46"></a>

### `save_split(arg0: str | os.PathLike[str], arg1: aspose.zip.cab.SplitCabSaveOptions) -> None`

#### Parameters

`arg0` — The existing directory where cabinet volumes will be created.

`arg1` — Options controlling volume names, size, checksums, and entry-source lifetime.

#### Raises

`ValueError` — `arg0` or `arg1` is null.

`FileNotFoundError` — `arg0` does not exist.

`OSError` — A destination volume already exists or an I/O error occurs.

`RuntimeError` — The archive has been disposed.

`RuntimeError` — The archive is prepared for extraction, or a CAB format limit is exceeded.

#### Remarks

For a file name of `volume`, this method creates volume1.cab, volume2.cab, ..., volume`n`.cab.

 

Existing volume files are not overwritten.

 

Volumes are written directly to their destination files without temporary files. Destination files may be incomplete until this method returns successfully. If saving fails, removal of volumes created by this call is attempted. Abrupt process termination may leave incomplete destination files.

### See Also

* namespace [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* assembly [Aspose.Zip](/zip/python-net/)

