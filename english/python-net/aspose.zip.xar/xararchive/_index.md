---
title: XarArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip.xar/xararchive/
---

## XarArchive class

This class represents a xar archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The XarArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`XarArchive(default_compression_settings: aspose.zip.xar.XarCompressionSettings \| None = None, /) -> None`](#member-__init__-4e5282ac323e8d4df551)|Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class.|
|[`XarArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.xar.XarLoadOptions \| None = None, /) -> None`](#member-__init__-46f43679504565399269)|Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class and composes an entry list can be extracted from the archive.|
|[`XarArchive(path: str \| os.PathLike[str], load_options: aspose.zip.xar.XarLoadOptions \| None = None, /) -> None`](#member-__init__-757c68f98cde12d26607)|Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|[`entries (read: typing.Iterable[aspose.zip.xar.XarEntry])`](#member-entries-d67be1283e8535496885)|Gets entries of [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, compression_settings: aspose.zip.xar.XarCompressionSettings \| None = None, /) -> aspose.zip.xar.XarArchive`](#member-create_entries-1fc2a55b4f454c8c142b)|Adds to the archive all the files and directories recursively in the directory given.|
|[`create_entry(name: str, source: typing.BinaryIO, compression_settings: aspose.zip.xar.XarCompressionSettings \| None = None, /) -> aspose.zip.xar.XarEntry`](#member-create_entry-c5f5c332442defc9d55c)|Create a single entry within the archive.|
|[`create_entry(name: str, source_path: str \| os.PathLike[str], open_immediately: bool = False, compression_settings: aspose.zip.xar.XarCompressionSettings \| None = None, /) -> aspose.zip.xar.XarEntry`](#member-create_entry-b190a859c8ab69686122)|Create a single entry within the archive.|
|[`delete_entry(arg0: aspose.zip.xar.XarEntry) -> aspose.zip.xar.XarArchive`](#member-delete_entry-550fa83327d90694208d)|Removes the first occurrence of a specific entry from the entry list.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files in the archive to the directory provided.|
|[`save(output: typing.BinaryIO, save_options: aspose.zip.xar.XarSaveOptions \| None = None, /) -> None`](#member-save-27e4f1d36bdd63dcba12)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.xar.XarSaveOptions \| None = None, /) -> None`](#member-save-a789542d468a17038173)|Saves archive to the destination file provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-3af7122a085e1da4fb61"></a>`__enter__() -> aspose.zip.xar.XarArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-4e5282ac323e8d4df551"></a>

### `XarArchive(default_compression_settings: aspose.zip.xar.XarCompressionSettings | None = None, /) -> None`

#### Parameters

`default_compression_settings` — The default compression settings, applyed to all entries of the archive.

<a id="member-__init__-46f43679504565399269"></a>

### `XarArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.xar.XarLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive. It must be seekable.

`load_options` — The options to load archive with.

#### Raises

`ValueError` — `source_stream` is null.

`ValueError` — `source_stream` is not seekable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — `source_stream` is not valid xar archive.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown when the stream has been disposed.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.xar.XarFileEntry.open](/zip/python-net/aspose.zip.xar/xarfileentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-__init__-757c68f98cde12d26607"></a>

### `XarArchive(path: str | os.PathLike[str], load_options: aspose.zip.xar.XarLoadOptions | None = None, /) -> None`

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

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — File at `path` is not valid xar archive.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.xar.XarFileEntry.open](/zip/python-net/aspose.zip.xar/xarfileentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-entries"></a><a id="member-entries-d67be1283e8535496885"></a>

### `entries (read: typing.Iterable[aspose.zip.xar.XarEntry])`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-create_entries"></a><a id="member-create_entries-1fc2a55b4f454c8c142b"></a>

### `create_entries(source_directory: str | os.PathLike[str], include_root_directory: bool = True, compression_settings: aspose.zip.xar.XarCompressionSettings | None = None, /) -> aspose.zip.xar.XarArchive`

#### Parameters

`source_directory` — Directory to compress.

`include_root_directory` — Indicates whether to include the root directory itself or not.

`compression_settings` — The compression settings used for added [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/) items.

#### Returns

Xar entry instance.

#### Raises

`ValueError` — `source_directory` is null.

`ValueError` — `source_directory` contains invalid characters such as ", &lt;, &gt;, or |.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. The specified path, file name, or both are too long.

`OSError` — `source_directory` stands for a file, not for a directory.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-create_entry"></a><a id="member-create_entry-c5f5c332442defc9d55c"></a>

### `create_entry(name: str, source: typing.BinaryIO, compression_settings: aspose.zip.xar.XarCompressionSettings | None = None, /) -> aspose.zip.xar.XarEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

`compression_settings` — The compression settings used for added [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/) item.

#### Returns

Xar entry instance.

#### Raises

`ValueError` — `name` is null.`source` is null.

`ValueError` — `name` is empty.

`RuntimeError` — Impossible to modify xar archive.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-create_entry-b190a859c8ab69686122"></a>

### `create_entry(name: str, source_path: str | os.PathLike[str], open_immediately: bool = False, compression_settings: aspose.zip.xar.XarCompressionSettings | None = None, /) -> aspose.zip.xar.XarEntry`

#### Parameters

`name` — The name of the entry.

`source_path` — Path to file to be compressed.

`open_immediately` — True, if open the file immediately, otherwise open the file on archive saving.

`compression_settings` — The compression settings used for added [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/) item.

#### Returns

Xar entry instance.

#### Raises

`ValueError` — `source_path` is null.

`ValueError` — The `source_path` is empty, contains only white spaces, or contains invalid characters. - or - File name, as a part of `name`, exceeds 100 symbols.

`PermissionError` — Access to file `source_path` is denied.

`OSError` — The specified `source_path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. - or - `name` is too long for xar.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `source_path` contains a colon (:) in the middle of the string.

`RuntimeError` — Impossible to modify xar archive.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `source_path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is disposed.

<a id="member-delete_entry"></a><a id="member-delete_entry-550fa83327d90694208d"></a>

### `delete_entry(arg0: aspose.zip.xar.XarEntry) -> aspose.zip.xar.XarArchive`

#### Parameters

`arg0` — The entry to remove from the entries list.

#### Returns

Xar entry instance.

#### Raises

`ValueError` — `arg0` is null.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — The archive is not opened for extraction.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — path is null

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — path is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-save"></a><a id="member-save-27e4f1d36bdd63dcba12"></a>

### `save(output: typing.BinaryIO, save_options: aspose.zip.xar.XarSaveOptions | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`save_options` — Options to save xar archive with.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output`Is not writable/readable or not seekable.

`RuntimeError` — Impossible to modify xar archive.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-save-a789542d468a17038173"></a>

### `save(destination_file_name: str | os.PathLike[str], save_options: aspose.zip.xar.XarSaveOptions | None = None, /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`save_options` — Options to save xar archive with.

#### Raises

`ValueError` — `destination_file_name` is null.

`RuntimeError` — Impossible to modify xar archive.

`RuntimeError` — Archive has been disposed and cannot be used.

`OSError` — An I/O error occurred while opening the file.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — `destination_file_name` specified a file that is read-only. -or- `destination_file_name` specified a directory. -or- The caller does not have the required permission.

### See Also

* namespace [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* assembly [Aspose.Zip](/zip/python-net/)

