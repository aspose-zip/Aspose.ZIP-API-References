---
title: LzxArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lzx/lzxarchive/
---

## LzxArchive class

This class represents a LZX (.lzx) archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The LzxArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`LzxArchive(extraction_source: typing.BinaryIO, load_options: aspose.zip.lzx.LzxLoadOptions \| None = None, /) -> None`](#member-__init__-2ef3ea6b295f3088f333)|Initializes a new instance of the [LzxArchive](/zip/python-net/aspose.zip.lzx/lzxarchive/) class and composes an entry list can be extracted from the archive.|
|[`LzxArchive(path: str \| os.PathLike[str], load_options: aspose.zip.lzx.LzxLoadOptions \| None = None, /) -> None`](#member-__init__-94649cab529cbf4833f4)|Initializes a new instance of the [LzxArchive](/zip/python-net/aspose.zip.lzx/lzxarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-7f0581c01942905bbfde"></a>`entries (read: typing.Sequence[aspose.zip.lzx.LzxArchiveEntry])`|Gets file entries of [LzxArchiveEntry](/zip/python-net/aspose.zip.lzx/lzxarchiveentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files and directories in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-5f6c659802d90b4834cc"></a>`__enter__() -> aspose.zip.lzx.LzxArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-2ef3ea6b295f3088f333"></a>

### `LzxArchive(extraction_source: typing.BinaryIO, load_options: aspose.zip.lzx.LzxLoadOptions | None = None, /) -> None`

#### Parameters

`extraction_source` — The source of the archive.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `extraction_source` is null.

`ValueError` — `extraction_source` does not support seeking.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong signature for archive. - or - The file is not a LZX archive.

`RuntimeError` — Thrown if the source stream has been disposed.Thrown if the stream has been closed.

`NotImplementedError` — Lzx archive contains merged entries.

`EOFError` — The `extraction_source` stream is too short.

`OSError` — An I/O error occurs.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.lzx.LzxArchiveEntry.extract](/zip/python-net/aspose.zip.lzx/lzxarchiveentry/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-__init__-94649cab529cbf4833f4"></a>

### `LzxArchive(path: str | os.PathLike[str], load_options: aspose.zip.lzx.LzxLoadOptions | None = None, /) -> None`

#### Parameters

`path` — The fully qualified or the relative path to the archive file.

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

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The file is corrupted.

`NotImplementedError` — Lzx archive contains merged entries.

`EOFError` — The file is too short.

`RuntimeError` — Thrown if the stream has been closed.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.lzx.LzxArchiveEntry.extract](/zip/python-net/aspose.zip.lzx/lzxarchiveentry/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — `arg0` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).`arg0` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`ValueError` — `arg0` is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").Invalid compression method.

`OSError` — The directory specified by path is a file. -or- The network name is not known.

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong password has been supplied. - or - Archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`EOFError` — Thrown when the end of the stream is reached unexpectedly.

#### Remarks

If the directory does not exist, it will be created.

### See Also

* namespace [aspose.zip.lzx](/zip/python-net/aspose.zip.lzx/)
* assembly [Aspose.Zip](/zip/python-net/)

