---
title: TarArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.tar/tararchive/
---

## TarArchive class

This class represents a tar archive file. Use it to compose, extract, or update tar archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The TarArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-a23a4fa2d4ee9d6db1c3"></a>`TarArchive() -> None`|Initializes a new instance of the [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) class.|
|[`TarArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.tar.TarLoadOptions \| None = None, /) -> None`](#member-__init__-99a5073eb68a1657b3d0)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.|
|[`TarArchive(path: str \| os.PathLike[str], load_options: aspose.zip.tar.TarLoadOptions \| None = None, /) -> None`](#member-__init__-1b5e24890faa8f644bdf)|Initializes a new instance of the [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-bdd614c5a24b934e65d6"></a>`entries (read: typing.Sequence[aspose.zip.tar.TarEntry])`|Gets entries of [TarEntry](/zip/python-net/aspose.zip.tar/tarentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.tar.TarArchive`](#member-create_entries-f515406d3f3862ad9b53)|Adds to the archive all the files and directories recursively in the directory given.|
|[`create_entry(name: str, source: typing.BinaryIO, file_info: str \| os.PathLike[str] \| None = None, /) -> aspose.zip.tar.TarEntry`](#member-create_entry-fb73e01ab17c0c20009d)|Create a single entry within the archive.|
|[`create_entry(name: str, path: str \| os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.tar.TarEntry`](#member-create_entry-93cb0dc9fada32c0b273)|Create a single entry within the archive.|
|[`delete_entry(entry: aspose.zip.tar.TarEntry, /) -> aspose.zip.tar.TarArchive`](#member-delete_entry-e07e3367d13da1d6d654)|Removes the first occurrence of a specific entry from the entry list.|
|[`delete_entry(entry_index: int, /) -> aspose.zip.tar.TarArchive`](#member-delete_entry-15cb3111a092b3dd9b12)|Removes the entry from the entry list by index.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files in the archive to the directory provided.|
|[`static from_g_zip(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`](#member-from_g_zip-d36027cb52377332f583)|Extracts supplied gzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: gzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_g_zip(path: str \| os.PathLike[str], /) -> aspose.zip.tar.TarArchive`](#member-from_g_zip-43883c17bc792d2ed982)|Extracts supplied gzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: gzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_lz4(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`](#member-from_lz4-d9491d187843ef040923)|Extracts supplied LZ4 archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: LZ4 archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_lz4(path: str \| os.PathLike[str], /) -> aspose.zip.tar.TarArchive`](#member-from_lz4-facb7017ebfc641b45eb)|Extracts supplied LZ4 archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: LZ4 archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_lzma(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`](#member-from_lzma-ceb0131e71e100d9718f)|Extracts supplied LZMA archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: LZMA archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_lzma(path: str \| os.PathLike[str], /) -> aspose.zip.tar.TarArchive`](#member-from_lzma-80c2f5b664014fcd6a57)|Extracts supplied LZMA archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: LZMA archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_l_zip(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`](#member-from_l_zip-31704f7808bc9cf65516)|Extracts supplied lzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: lzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_l_zip(path: str \| os.PathLike[str], /) -> aspose.zip.tar.TarArchive`](#member-from_l_zip-b0368da9b5c15e157b6c)|Extracts supplied lzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: lzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_xz(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`](#member-from_xz-16b13793d9617127d5a0)|Extracts supplied xz format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: xz archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_xz(path: str \| os.PathLike[str], /) -> aspose.zip.tar.TarArchive`](#member-from_xz-953942cd744fd7bb1294)|Extracts supplied xz format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: xz archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_z(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`](#member-from_z-2cd39f3d1e170d68cd15)|Extracts supplied Z format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: Z archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_z(path: str \| os.PathLike[str], /) -> aspose.zip.tar.TarArchive`](#member-from_z-07a7e007709c1d134feb)|Extracts supplied Z format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: Z archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_zstandard(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`](#member-from_zstandard-4ef7e3fb8c599c143b8c)|Extracts supplied Zstandard archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: Zstandard archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`static from_zstandard(path: str \| os.PathLike[str], /) -> aspose.zip.tar.TarArchive`](#member-from_zstandard-9c42c947d69a54c6722f)|Extracts supplied Zstandard archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: Zstandard archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|[`save(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save-420d408a72bb440e4122)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save-a9be51482de87f800eb9)|Saves archive to a destination file provided.|
|[`save_gzipped(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_gzipped-1fe4498138b657355de2)|Saves archive to the stream with gzip compression.|
|[`save_gzipped(path: str \| os.PathLike[str], format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_gzipped-2ee441938a31516af53b)|Saves archive to the file by path with gzip compression.|
|[`save_lz4_compressed(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_lz4_compressed-36f8386f6aac314db3b8)|Saves archive to the stream with LZ4 compression.|
|[`save_lz4_compressed(path: str \| os.PathLike[str], format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_lz4_compressed-3a31b4469ebc56b5be70)|Saves archive to the file by path with LZ4 compression.|
|[`save_lzma_compressed(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_lzma_compressed-747a5fd1229083148e3d)|Saves archive to the stream with LZMA compression.|
|[`save_lzma_compressed(path: str \| os.PathLike[str], format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_lzma_compressed-fdd40abc20c545ebb9cf)|Saves archive to the file by path with lzma compression.|
|[`save_lzipped(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_lzipped-108129ff350c2d9c6825)|Saves archive to the stream with lzip compression.|
|[`save_lzipped(path: str \| os.PathLike[str], format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_lzipped-6284b2eb3f53d1a18f99)|Saves archive to the file by path with lzip compression.|
|[`save_xz_compressed(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat \| None = None, settings: aspose.zip.xz.settings.XzArchiveSettings \| None = None, /) -> None`](#member-save_xz_compressed-f08732184ff87ad82317)|Saves archive to the stream with xz compression.|
|[`save_xz_compressed(path: str \| os.PathLike[str], format: aspose.zip.tar.TarFormat \| None = None, settings: aspose.zip.xz.settings.XzArchiveSettings \| None = None, /) -> None`](#member-save_xz_compressed-2f393df2f1b3526fa86f)|Saves archive to the path by path with xz compression.|
|[`save_z_compressed(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_z_compressed-4ba6dbf0e1d259827194)|Saves archive to the stream with Z compression.|
|[`save_z_compressed(path: str \| os.PathLike[str], format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_z_compressed-f7bd483f6b79c7af7de9)|Saves archive to the path by path with Z compression.|
|[`save_zstandard(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_zstandard-1087beeff3ee5b9d7711)|Saves archive to the stream with Zstandard compression.|
|[`save_zstandard(path: str \| os.PathLike[str], format: aspose.zip.tar.TarFormat \| None = None, /) -> None`](#member-save_zstandard-5ce8c5006c709c7d4ce5)|Saves archive to the file by path with Zstandard compression.|
|<a id="member-__enter__"></a><a id="member-__enter__-13806ff02faf0cf79516"></a>`__enter__() -> aspose.zip.tar.TarArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-99a5073eb68a1657b3d0"></a>

### `TarArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.tar.TarLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive. It must be seekable.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `source_stream` is not seekable.

`ValueError` — `source_stream` is null.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.tar.TarEntry.open](/zip/python-net/aspose.zip.tar/tarentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-__init__-1b5e24890faa8f644bdf"></a>

### `TarArchive(path: str | os.PathLike[str], load_options: aspose.zip.tar.TarLoadOptions | None = None, /) -> None`

#### Parameters

`path` — The path to the archive file.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.tar.TarEntry.open](/zip/python-net/aspose.zip.tar/tarentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-create_entries"></a><a id="member-create_entries-f515406d3f3862ad9b53"></a>

### `create_entries(source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`source_directory` — Directory to compress.

`include_root_directory` — Indicates whether to include the root directory itself or not.

#### Returns

The archive with entries composed.

#### Raises

`ValueError` — `source_directory` is null.

`ValueError` — `source_directory` contains invalid characters such as ", &lt;, &gt;, or |.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. The specified path, file name, or both are too long.

`RuntimeError` — Archive has been disposed and cannot be used

<a id="member-create_entry"></a><a id="member-create_entry-fb73e01ab17c0c20009d"></a>

### `create_entry(name: str, source: typing.BinaryIO, file_info: str | os.PathLike[str] | None = None, /) -> aspose.zip.tar.TarEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

`file_info` — The metadata of file or folder to be compressed.

#### Returns

Tar entry instance.

#### Raises

`OSError` — `name` is too long for tar as of IEEE 1003.1-1998 standard.

`ValueError` — File name, as a part of `name`, exceeds 100 symbols.

`RuntimeError` — Archive has been disposed and cannot be used

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `file_info` parameter does not affect the entry name.

 

`file_info` can refer to System.IO.DirectoryInfo if the entry is directory.

<a id="member-create_entry-93cb0dc9fada32c0b273"></a>

### `create_entry(name: str, path: str | os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.tar.TarEntry`

#### Parameters

`name` — The name of the entry.

`path` — Path to file to be compressed.

`open_immediately` — True, if open the file immediately, otherwise open the file on archive saving.

#### Returns

Tar entry instance.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters. - or - File name, as a part of `name`, exceeds 100 symbols.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. - or - `name` is too long for tar as of IEEE 1003.1-1998 standard.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`RuntimeError` — Archive has been disposed and cannot be used

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is disposed.

<a id="member-delete_entry"></a><a id="member-delete_entry-e07e3367d13da1d6d654"></a>

### `delete_entry(entry: aspose.zip.tar.TarEntry, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`entry` — The entry to remove from the entries list.

#### Returns

The archive with the entry deleted.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used

<a id="member-delete_entry-15cb3111a092b3dd9b12"></a>

### `delete_entry(entry_index: int, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`entry_index` — The zero-based index of the entry to remove.

#### Returns

The archive with the entry deleted.

#### Raises

`ValueError` — `entry_index` is less than 0.-or- `entry_index` is equal to or greater than `Entries` count.

`RuntimeError` — Archive has been disposed and cannot be used

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — The extraction was canceled.

`ValueError` — Destination directory is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — Path is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. - or - path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. - or - The network name is not known.

<a id="member-from_g_zip"></a><a id="member-from_g_zip-d36027cb52377332f583"></a>

### `static from_g_zip(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`source` — The source of the archive.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

GZip extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_g_zip-43883c17bc792d2ed982"></a>

### `static from_g_zip(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive`

#### Parameters

`path` — The path to the archive file.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` is in an invalid format.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`OSError` — An I/O error occurred while opening the file.

#### Remarks

GZip extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_lz4"></a><a id="member-from_lz4-d9491d187843ef040923"></a>

### `static from_lz4(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`source` — The source of the archive.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`ValueError` — Cannot read from `source`

`ValueError` — `source` is null.

`EOFError` — `source` is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The `source` has the wrong signature.

`RuntimeError` — Thrown if the source stream has been disposed.

#### Remarks

LZ4 extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_lz4-facb7017ebfc641b45eb"></a>

### `static from_lz4(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive`

#### Parameters

`path` — The path to the archive file.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` is in an invalid format.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`EOFError` — The file is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The file has the wrong signature.

`OSError` — An I/O error occurred while opening the file.

`RuntimeError` — The archive is prepared for composition.

#### Remarks

LZ4 extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_lzma"></a><a id="member-from_lzma-ceb0131e71e100d9718f"></a>

### `static from_lzma(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`source` — The source of the archive.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

`ValueError` — `source` is null.

`OSError` — An I/O error occurs.

#### Remarks

LZMA extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_lzma-80c2f5b664014fcd6a57"></a>

### `static from_lzma(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive`

#### Parameters

`path` — The path to the archive file.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` is in an invalid format.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`OSError` — An I/O error occurred while opening the file.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

#### Remarks

LZMA extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_l_zip"></a><a id="member-from_l_zip-31704f7808bc9cf65516"></a>

### `static from_l_zip(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`source` — The source of the archive.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`ValueError` — `source` is not seekable.

`ValueError` — `source` is null.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

`OSError` — An I/O error occurs.

`RuntimeError` — Archive headers and service information were not read.

#### Remarks

Lzip extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_l_zip-b0368da9b5c15e157b6c"></a>

### `static from_l_zip(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive`

#### Parameters

`path` — The path to the archive file.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` is in an invalid format.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`OSError` — An I/O error occurs.

`RuntimeError` — Archive headers and service information were not read.

#### Remarks

Lzip extraction stream is not seekable by the nature of compression algorithm. Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_xz"></a><a id="member-from_xz-16b13793d9617127d5a0"></a>

### `static from_xz(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`source` — The source of the archive.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

`ValueError` — `source` is null.

`OSError` — An I/O error occurs.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

`RuntimeError` — Archive headers and service information were not read.

#### Remarks

Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_xz-953942cd744fd7bb1294"></a>

### `static from_xz(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive`

#### Parameters

`path` — The path to the archive file.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` is in an invalid format.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`OSError` — An I/O error occurred while opening the file.

#### Remarks

Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_z"></a><a id="member-from_z-2cd39f3d1e170d68cd15"></a>

### `static from_z(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`source` — The source of the archive.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

`ValueError` — `source` is not seekable.

`ValueError` — `source` is null.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

#### Remarks

Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_z-07a7e007709c1d134feb"></a>

### `static from_z(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive`

#### Parameters

`path` — The path to the archive file.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` is in an invalid format.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`OSError` — An I/O error occurred while opening the file.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

#### Remarks

Tar archive provides facility to extract arbitrary record, so it has to operate seekable stream under the hood.

<a id="member-from_zstandard"></a><a id="member-from_zstandard-4ef7e3fb8c599c143b8c"></a>

### `static from_zstandard(source: typing.BinaryIO, /) -> aspose.zip.tar.TarArchive`

#### Parameters

`source` — The source of the archive.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`OSError` — Zstandard stream is corrupted or not readable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Data is corrupted.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

<a id="member-from_zstandard-9c42c947d69a54c6722f"></a>

### `static from_zstandard(path: str | os.PathLike[str], /) -> aspose.zip.tar.TarArchive`

#### Parameters

`path` — The path to the archive file.

#### Returns

An instance of [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` is in an invalid format.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`OSError` — Zstandard stream is corrupted or not readable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Data is corrupted.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

<a id="member-save"></a><a id="member-save-420d408a72bb440e4122"></a>

### `save(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`ValueError` — `output` is not writable. - or - `output` is the same stream we extract from. Archive has been disposed and cannot be used - OR - It is impossible to save archive in `format` due to format restrictions.

#### Remarks

`output` must be writable.

<a id="member-save-a9be51482de87f800eb9"></a>

### `save(destination_file_name: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`ValueError` — `destination_file_name` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.

`ValueError` — `destination_file_name` is null.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `destination_file_name` is invalid, (for example, it is on an unmapped drive).

`OSError` — An I/O error occurred while opening the file.

`PermissionError` — `destination_file_name` specified a file that is read-only and access is not Read.-or- path specified a directory.-or- The caller does not have the required permission.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `destination_file_name` is in an invalid format.

`FileNotFoundError` — The file is not found.

`RuntimeError` — Archive has been disposed and cannot be used

#### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

<a id="member-save_gzipped"></a><a id="member-save_gzipped-1fe4498138b657355de2"></a>

### `save_gzipped(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used

#### Remarks

`output` must be writable.

<a id="member-save_gzipped-2ee441938a31516af53b"></a>

### `save_gzipped(path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by InvalidPathChars.

`ValueError` — `path` is null.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `path` is invalid, (for example, it is on an unmapped drive).

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `path` is in an invalid format.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

<a id="member-save_lz4_compressed"></a><a id="member-save_lz4_compressed-36f8386f6aac314db3b8"></a>

### `save_lz4_compressed(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

#### Remarks

`output` must be writable.

<a id="member-save_lz4_compressed-3a31b4469ebc56b5be70"></a>

### `save_lz4_compressed(path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by InvalidPathChars.

`ValueError` — `path` is null.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `path` is invalid, (for example, it is on an unmapped drive).

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `path` is in an invalid format.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

<a id="member-save_lzma_compressed"></a><a id="member-save_lzma_compressed-747a5fd1229083148e3d"></a>

### `save_lzma_compressed(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

#### Remarks

`output` must be writable.

 Important: tar archive is composed then compressed within this method, its content is kept internally. Beware of memory consumption.

<a id="member-save_lzma_compressed-fdd40abc20c545ebb9cf"></a>

### `save_lzma_compressed(path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by InvalidPathChars.

`ValueError` — `path` is null.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `path` is invalid, (for example, it is on an unmapped drive).

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `path` is in an invalid format.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

#### Remarks

Important: tar archive is composed then compressed within this method, its content is kept internally. Beware of memory consumption.

<a id="member-save_lzipped"></a><a id="member-save_lzipped-108129ff350c2d9c6825"></a>

### `save_lzipped(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used

#### Remarks

`output` must be writable.

<a id="member-save_lzipped-6284b2eb3f53d1a18f99"></a>

### `save_lzipped(path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by InvalidPathChars.

`ValueError` — `path` is null.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `path` is invalid, (for example, it is on an unmapped drive).

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `path` is in an invalid format.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

<a id="member-save_xz_compressed"></a><a id="member-save_xz_compressed-f08732184ff87ad82317"></a>

### `save_xz_compressed(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

`settings` — Set of setting particular xz archive: dictionary size, block size, check type.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

#### Remarks

`output`The stream must be writable.

<a id="member-save_xz_compressed-2f393df2f1b3526fa86f"></a>

### `save_xz_compressed(path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

`settings` — Set of setting particular xz archive: dictionary size, block size, check type.

#### Raises

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by InvalidPathChars.

`ValueError` — `path` is null.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `path` is invalid, (for example, it is on an unmapped drive).

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `path` is in an invalid format.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

<a id="member-save_z_compressed"></a><a id="member-save_z_compressed-4ba6dbf0e1d259827194"></a>

### `save_z_compressed(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used

#### Remarks

`output` must be writable.

<a id="member-save_z_compressed-f7bd483f6b79c7af7de9"></a>

### `save_z_compressed(path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by InvalidPathChars.

`ValueError` — `path` is null.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `path` is invalid, (for example, it is on an unmapped drive).

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `path` is in an invalid format.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

<a id="member-save_zstandard"></a><a id="member-save_zstandard-1087beeff3ee5b9d7711"></a>

### `save_zstandard(output: typing.BinaryIO, format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used

`OSError` — An I/O error occurs.

#### Remarks

`output` must be writable.

<a id="member-save_zstandard-5ce8c5006c709c7d4ce5"></a>

### `save_zstandard(path: str | os.PathLike[str], format: aspose.zip.tar.TarFormat | None = None, /) -> None`

#### Parameters

`path` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`format` — Defines the tar header format. Null value will be treated as USTar when possible.

#### Raises

`PermissionError` — The caller does not have the required permission. -or- `path` specified a read-only file or directory.

`ValueError` — `path` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by InvalidPathChars.

`ValueError` — `path` is null.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `path` is invalid, (for example, it is on an unmapped drive).

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `path` is in an invalid format.

`RuntimeError` — Archive has been disposed and cannot be used

### See Also

* namespace [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* assembly [Aspose.Zip](/zip/python-net/)

