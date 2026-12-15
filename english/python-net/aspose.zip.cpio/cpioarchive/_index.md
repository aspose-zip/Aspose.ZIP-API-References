---
title: CpioArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.cpio/cpioarchive/
---

## CpioArchive class

This class represents cpio archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The CpioArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-7ba67d96d19c85004b50"></a>`CpioArchive() -> None`|Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class.|
|[`CpioArchive(source_stream: typing.BinaryIO, /) -> None`](#member-__init__-5f39ab9a30772f454bfc)|Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class and composes an entry list can be extracted from the archive.|
|[`CpioArchive(path: str \| os.PathLike[str], /) -> None`](#member-__init__-41665c8b5ee7da206a00)|Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-97a9b1ce29621c0221cd"></a>`entries (read: typing.Sequence[aspose.zip.cpio.CpioEntry])`|Gets entries of [CpioEntry](/zip/python-net/aspose.zip.cpio/cpioentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.cpio.CpioArchive`](#member-create_entries-d87af8181f91aa40360b)|Adds to the archive all the files and directories recursively in the directory given.|
|[`create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.cpio.CpioEntry`](#member-create_entry-911a0ce445885418e9c7)|Create a single entry within the archive.|
|[`create_entry(name: str, source_path: str \| os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.cpio.CpioEntry`](#member-create_entry-83779f23bc5e2ec9c51e)|Create a single entry within the archive.|
|[`delete_entry(entry: aspose.zip.cpio.CpioEntry, /) -> aspose.zip.cpio.CpioArchive`](#member-delete_entry-4ae919b4dcc48861909c)|Removes the first occurrence of a specific entry from the entry list.|
|[`delete_entry(entry_index: int, /) -> aspose.zip.cpio.CpioArchive`](#member-delete_entry-2e2d02dd3baba2308cc7)|Removes the entry from the entry list by index.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files in the archive to the directory provided.|
|[`save(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save-695920d384ce5e744f4e)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save-e8406db0ee50cab88d6c)|Saves archive to a destination file provided.|
|[`save_gzipped(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_gzipped-07c7511adb9d34a1980d)|Saves archive to the stream with gzip compression.|
|[`save_gzipped(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_gzipped-114ee36d2bbde2975176)|Saves archive to the file by path with gzip compression.|
|[`save_lzma_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_lzma_compressed-12dab75f9c9c53c3a963)|Saves the archive to the stream with LZMA compression.|
|[`save_lzma_compressed(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_lzma_compressed-1740a285cd62178f2c44)|Saves the archive to the file by path with lzma compression.|
|[`save_lzipped(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_lzipped-6403fc63c5d7fdc830ae)|Saves archive to the stream with lzip compression.|
|[`save_lzipped(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_lzipped-3ad71d41c04ea3a748a6)|Saves archive to the file by path with lzip compression.|
|[`save_xz_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, settings: aspose.zip.xz.settings.XzArchiveSettings \| None = None, /) -> None`](#member-save_xz_compressed-18d3798a6d49bcdd5b4a)|Saves archive to the stream with xz compression.|
|[`save_xz_compressed(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, settings: aspose.zip.xz.settings.XzArchiveSettings \| None = None, /) -> None`](#member-save_xz_compressed-817d422debe2b76f9edd)|Saves archive to the path by path with xz compression.|
|[`save_z_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_z_compressed-c70ac44d7ea4a5714532)|Saves archive to the stream with Z compression.|
|[`save_z_compressed(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_z_compressed-f4b32b331734ef2a0f14)|Saves archive to the path by path with Z compression.|
|[`save_zstandard(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_zstandard-eb06415ae18a07243a39)|Saves archive to the stream with Zstandard compression.|
|[`save_zstandard(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-save_zstandard-62b7bf36d2f2e2025db2)|Saves archive to the file by path with Zstandard compression.|
|<a id="member-__enter__"></a><a id="member-__enter__-7682a414838e5165a324"></a>`__enter__() -> aspose.zip.cpio.CpioArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-5f39ab9a30772f454bfc"></a>

### `CpioArchive(source_stream: typing.BinaryIO, /) -> None`

#### Parameters

`source_stream` — The source of the archive. It must be seekable.

#### Raises

`ValueError` — `source_stream` is null.

`ValueError` — `source_stream` is not seekable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — `source_stream` is not valid cpio archive.

`EOFError` — Thrown when the end of the stream is reached before all header bytes or name bytes have been read.

`RuntimeError` — Thrown if the source stream has been disposed.

`OSError` — An I/O error occurs.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.cpio.CpioEntry.open](/zip/python-net/aspose.zip.cpio/cpioentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-__init__-41665c8b5ee7da206a00"></a>

### `CpioArchive(path: str | os.PathLike[str], /) -> None`

#### Parameters

`path` — The path to the archive file.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`EOFError` — Thrown when the end of the stream is reached before all header bytes or name bytes have been read.

`RuntimeError` — Thrown if the source stream has been disposed.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.cpio.CpioEntry.open](/zip/python-net/aspose.zip.cpio/cpioentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-create_entries"></a><a id="member-create_entries-d87af8181f91aa40360b"></a>

### `create_entries(source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.cpio.CpioArchive`

#### Parameters

`source_directory` — Directory to compress.

`include_root_directory` — Indicates whether to include the root directory itself or not.

#### Returns

Cpio entry instance.

#### Raises

`ValueError` — `source_directory` is null.

`ValueError` — `source_directory` contains invalid characters such as ", &lt;, &gt;, or |.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. The specified path, file name, or both are too long.

`OSError` — `source_directory` stands for a file, not for a directory.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-create_entry"></a><a id="member-create_entry-911a0ce445885418e9c7"></a>

### `create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.cpio.CpioEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

#### Returns

Cpio entry instance.

#### Raises

`ValueError` — `name` is null.`source` is null.

`ValueError` — `name` is empty.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-create_entry-83779f23bc5e2ec9c51e"></a>

### `create_entry(name: str, source_path: str | os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.cpio.CpioEntry`

#### Parameters

`name` — The name of the entry.

`source_path` — Path to file to be compressed.

`open_immediately` — True, if open the file immediately, otherwise open the file on archive saving.

#### Returns

Cpio entry instance.

#### Raises

`ValueError` — `source_path` is null.

`ValueError` — The `source_path` is empty, contains only white spaces, or contains invalid characters. - or - File name, as a part of `name`, exceeds 100 symbols.

`PermissionError` — Access to file `source_path` is denied.

`OSError` — The specified `source_path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. - or - `name` is too long for cpio.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `source_path` contains a colon (:) in the middle of the string.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `source_path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is disposed.

<a id="member-delete_entry"></a><a id="member-delete_entry-4ae919b4dcc48861909c"></a>

### `delete_entry(entry: aspose.zip.cpio.CpioEntry, /) -> aspose.zip.cpio.CpioArchive`

#### Parameters

`entry` — The entry to remove from the entries list.

#### Returns

Cpio entry instance.

#### Raises

`ValueError` — `entry` is null.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-delete_entry-2e2d02dd3baba2308cc7"></a>

### `delete_entry(entry_index: int, /) -> aspose.zip.cpio.CpioArchive`

#### Parameters

`entry_index` — The zero-based index of the entry to remove.

#### Returns

The archive with the entry deleted.

#### Raises

`ValueError` — `entry_index` is less than 0.-or- `entry_index` is equal to or greater than `Entries` count.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — Path is null

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, a path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — Path is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-save"></a><a id="member-save-695920d384ce5e744f4e"></a>

### `save(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`output` — Destination stream.

`cpio_format` — Defines cpio header format.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable. - or - `output` is the same stream we extract from. - OR - It is impossible to save archive in `cpio_format` due to format restrictions.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

`output` must be writable.

<a id="member-save-e8406db0ee50cab88d6c"></a>

### `save(destination_file_name: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`cpio_format` — Defines cpio header format.

#### Raises

`ValueError` — `destination_file_name` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.

`ValueError` — `destination_file_name` is null.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `destination_file_name` is invalid, (for example, it is on an unmapped drive).

`OSError` — An I/O error occurred while opening the file.

`PermissionError` — `destination_file_name`Specified a file is read-only and access is not Read.-or- path specified a directory.-or- The caller does not have the required permission.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `destination_file_name` is in an invalid format.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

<a id="member-save_gzipped"></a><a id="member-save_gzipped-07c7511adb9d34a1980d"></a>

### `save_gzipped(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`output` — Destination stream.

`cpio_format` — Defines cpio header format.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

`output` must be writable.

<a id="member-save_gzipped-114ee36d2bbde2975176"></a>

### `save_gzipped(path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`cpio_format` — Defines cpio header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.

`ValueError` — `path` is `null`.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`OSError` — An I/O error occurs.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

<a id="member-save_lzma_compressed"></a><a id="member-save_lzma_compressed-12dab75f9c9c53c3a963"></a>

### `save_lzma_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`output` — Destination stream.

`cpio_format` — Defines cpio header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — The stream does not support writing, or the stream is already closed.

#### Remarks

`output` must be writable.

 Important: cpio archive is composed then compressed within this method, its content is kept internally. Beware of memory consumption.

<a id="member-save_lzma_compressed-1740a285cd62178f2c44"></a>

### `save_lzma_compressed(path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`cpio_format` — Defines cpio header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is `null`.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`OSError` — An I/O error occurs.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

#### Remarks

Important: cpio archive is composed then compressed within this method, its content is kept internally. Beware of memory consumption.

<a id="member-save_lzipped"></a><a id="member-save_lzipped-6403fc63c5d7fdc830ae"></a>

### `save_lzipped(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`output` — Destination stream.

`cpio_format` — Defines cpio header format.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

`output` must be writable.

<a id="member-save_lzipped-3ad71d41c04ea3a748a6"></a>

### `save_lzipped(path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`cpio_format` — Defines cpio header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.

`ValueError` — `path` is `null`.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`OSError` — An I/O error occurs.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

<a id="member-save_xz_compressed"></a><a id="member-save_xz_compressed-18d3798a6d49bcdd5b4a"></a>

### `save_xz_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`cpio_format` — Defines cpio header format.

`settings` — Set of setting particular xz archive: dictionary size, block size, check type.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

`output`The stream must be writable.

<a id="member-save_xz_compressed-817d422debe2b76f9edd"></a>

### `save_xz_compressed(path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`cpio_format` — Defines cpio header format.

`settings` — Set of setting particular xz archive: dictionary size, block size, check type.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is `null`.

`OSError` — An I/O error occurs.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

<a id="member-save_z_compressed"></a><a id="member-save_z_compressed-c70ac44d7ea4a5714532"></a>

### `save_z_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`output` — Destination stream.

`cpio_format` — Defines cpio header format.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

`output` must be writable.

<a id="member-save_z_compressed-f4b32b331734ef2a0f14"></a>

### `save_z_compressed(path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`cpio_format` — Defines cpio header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is `null`.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`OSError` — An I/O error occurs.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

<a id="member-save_zstandard"></a><a id="member-save_zstandard-eb06415ae18a07243a39"></a>

### `save_zstandard(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`output` — Destination stream.

`cpio_format` — Defines cpio header format.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

`output` must be writable.

<a id="member-save_zstandard-62b7bf36d2f2e2025db2"></a>

### `save_zstandard(path: str | os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`cpio_format` — Defines cpio header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.

`ValueError` — `path` is `null`.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`OSError` — An I/O error occurs.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

### See Also

* namespace [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* assembly [Aspose.Zip](/zip/python-net/)

