---
title: LhaArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lha/lhaarchive/
---

## LhaArchive class

This class represents a LHA (.lzh) archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The LhaArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`LhaArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.lha.LhaLoadOptions \| None = None, /) -> None`](#member-__init__-73e0460aa37cdfa20e7c)|Initializes a new instance of the [LhaArchive](/zip/python-net/aspose.zip.lha/lhaarchive/) class and composes an entry list can be extracted from the archive.|
|[`LhaArchive(path: str \| os.PathLike[str], load_options: aspose.zip.lha.LhaLoadOptions \| None = None, /) -> None`](#member-__init__-251f404eda8e4fb683b6)|Initializes a new instance of the [LhaArchive](/zip/python-net/aspose.zip.lha/lhaarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-be7abfef92b91751bf43"></a>`entries (read: typing.Sequence[aspose.zip.lha.LhaArchiveEntry])`|Gets file entries of [LhaArchiveEntry](/zip/python-net/aspose.zip.lha/lhaarchiveentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files and directories in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-4ed6be727de3e9767855"></a>`__enter__() -> aspose.zip.lha.LhaArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-73e0460aa37cdfa20e7c"></a>

### `LhaArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.lha.LhaLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `source_stream` is null

`ValueError` — `source_stream` is unseekable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Inappropriate data found.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown when the object has been disposed.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.lha.LhaArchiveEntry.extract](/zip/python-net/aspose.zip.lha/lhaarchiveentry/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-__init__-251f404eda8e4fb683b6"></a>

### `LhaArchive(path: str | os.PathLike[str], load_options: aspose.zip.lha.LhaLoadOptions | None = None, /) -> None`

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

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown when the object has been disposed.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.lha.LhaArchiveEntry.extract](/zip/python-net/aspose.zip.lha/lhaarchiveentry/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — `arg0` is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — `arg0` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong password has been supplied. - or - Archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Thrown when the object has been disposed.

#### Remarks

If the directory does not exist, it will be created.

### Remarks

Only the following compression methods are supported: 

- Method: Explanation
- lh0: Uncompressed
- lh4: 8 KiB sliding dictionary and static Huffman
- lh5: 16 KiB sliding dictionary and static Huffman
- lh6: 64 KiB sliding dictionary and static Huffman
- lh7: 128 KiB sliding dictionary and static Huffman
- lhx: 1 Mib sliding dictionary and static Huffman
- lhd: Directory

### See Also

* namespace [aspose.zip.lha](/zip/python-net/aspose.zip.lha/)
* assembly [Aspose.Zip](/zip/python-net/)

