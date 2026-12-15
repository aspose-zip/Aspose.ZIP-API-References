---
title: ArjArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.arj/arjarchive/
---

## ArjArchive class

This class represents an ARJ archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The ArjArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`ArjArchive(extraction_source: typing.BinaryIO, load_options: aspose.zip.arj.ArjLoadOptions \| None = None, /) -> None`](#member-__init__-3f800c2fe9f132c8d53b)|Initializes a new instance of the [ArjArchive](/zip/python-net/aspose.zip.arj/arjarchive/) class and composes an entry list can be extracted from the archive.|
|[`ArjArchive(path: str \| os.PathLike[str], load_options: aspose.zip.arj.ArjLoadOptions \| None = None, /) -> None`](#member-__init__-eb4991c2f1f3b2603335)|Initializes a new instance of the [ArjArchive](/zip/python-net/aspose.zip.arj/arjarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|[`commentary (read: str)`](#member-commentary-f5999b7ed88bb8129a43)|Gets the commentary.|
|<a id="member-entries"></a><a id="member-entries-3fd3b19125e91ff225a0"></a>`entries (read: typing.Sequence[aspose.zip.arj.ArjEntryPlain])`|Gets entries of [ArjEntryPlain](/zip/python-net/aspose.zip.arj/arjentryplain/) type constituting the ARJ archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|[`name (read: str)`](#member-name-c35e26ded0ecf5a176f1)|Gets the original name.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all entries to the specified directory.|
|<a id="member-__enter__"></a><a id="member-__enter__-8333857616ff1995c91b"></a>`__enter__() -> aspose.zip.arj.ArjArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-3f800c2fe9f132c8d53b"></a>

### `ArjArchive(extraction_source: typing.BinaryIO, load_options: aspose.zip.arj.ArjLoadOptions | None = None, /) -> None`

#### Parameters

`extraction_source` — The source of the archive.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `extraction_source` is null.

`ValueError` — &gt;`extraction_source` does not support seeking.

`EOFError` — Thrown when the end of the stream is reached before all ARJ headers have been read.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong signature for archive. - or - The file is not an ARJ archive.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — The archive is garbled.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.arj.ArjEntryPlain.extract](/zip/python-net/aspose.zip.arj/arjentryplain/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-__init__-eb4991c2f1f3b2603335"></a>

### `ArjArchive(path: str | os.PathLike[str], load_options: aspose.zip.arj.ArjLoadOptions | None = None, /) -> None`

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

`EOFError` — Thrown when the end of the stream is reached before all header bytes or name bytes have been read.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The ARJ magic number is invalid or the header size is out of range.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.arj.ArjEntryPlain.extract](/zip/python-net/aspose.zip.arj/arjentryplain/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-commentary"></a><a id="member-commentary-f5999b7ed88bb8129a43"></a>

### `commentary (read: str)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>

### `name (read: str)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The directory to extract the entries to.

#### Raises

`ValueError` — Thrown when the `arg0` is null.

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Checksum mismatch for headers or data. - or - Archive is corrupted.

`NotImplementedError` — Entry compressed with method 4.

### Remarks

Only the following compression methods are supported: 

- Method: Explanation
- 0: Uncompressed
- 1: Combination of LZ77 and adaptive Huffman coding. Best ratio.
- 2: Combination of LZ77 and adaptive Huffman coding.
- 3: Combination of LZ77 and adaptive Huffman coding. Best speed.

### See Also

* namespace [aspose.zip.arj](/zip/python-net/aspose.zip.arj/)
* assembly [Aspose.Zip](/zip/python-net/)

