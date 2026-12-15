---
title: Lz4Archive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lz4/lz4archive/
---

## Lz4Archive class

This class represents LZ4 archive file. Use it to extract or compose LZ4 archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The Lz4Archive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`Lz4Archive(settings: aspose.zip.lz4.Lz4ArchiveSetting \| None = None, /) -> None`](#member-__init__-1bf5e64d7a6648e1f149)|Initializes a new instance of the [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/) class prepared for compressing.|
|[`Lz4Archive(source_stream: typing.BinaryIO, load_options: aspose.zip.lz4.Lz4LoadOptions \| None = None, /) -> None`](#member-__init__-73bc0150478549153742)|Initializes a new instance of the [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/) class prepared for decompressing.|
|[`Lz4Archive(path: str \| os.PathLike[str], load_options: aspose.zip.lz4.Lz4LoadOptions \| None = None, /) -> None`](#member-__init__-b819d177ae3ee33bdd47)|Initializes a new instance of the [Lz4Archive](/zip/python-net/aspose.zip.lz4/lz4archive/) class.|
### Properties
| Name | Description |
| :- | :- |
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|[`name (read: str)`](#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the archive to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the archive to the file by path.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts content of the archive to the directory provided.|
|[`open() -> typing.BinaryIO`](#member-open-4ef9083ee407a24c2366)|Opens the archive for extraction and provides a stream with archive content.|
|[`save(output: typing.BinaryIO, /) -> None`](#member-save-63cc3953d29401b0f760)|Saves lz4 archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], /) -> None`](#member-save-7a87642dedb88999c864)|Saves archive to the destination file provided.|
|[`set_source(tar_archive: aspose.zip.tar.TarArchive, format: aspose.zip.tar.TarFormat = aspose.zip.tar.TarFormat.US_TAR, /) -> None`](#member-set_source-1d814dd30180879896e8)|Sets the content to be compressed within the archive.|
|[`set_source(source: typing.BinaryIO, /) -> None`](#member-set_source-1820724610f8e597102b)|Sets the content to be compressed within the archive.|
|[`set_source(path: str \| os.PathLike[str], /) -> None`](#member-set_source-37834c71ad3448bd12a2)|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-c76f67094a30e7f0e6ac"></a>`__enter__() -> aspose.zip.lz4.Lz4Archive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-1bf5e64d7a6648e1f149"></a>

### `Lz4Archive(settings: aspose.zip.lz4.Lz4ArchiveSetting | None = None, /) -> None`

#### Parameters

`settings` — The setting of the composed archive.

<a id="member-__init__-73bc0150478549153742"></a>

### `Lz4Archive(source_stream: typing.BinaryIO, load_options: aspose.zip.lz4.Lz4LoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`load_options` — The options to load archive with.

#### Raises

`ValueError` — Cannot read from `source_stream`

`ValueError` — `source_stream` is null.

`EOFError` — `source_stream` is too short.

`RuntimeError` — Thrown when the stream has been disposed.Thrown if the source stream has been disposed.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The `source_stream` has wrong signature.

`OSError` — An I/O error occurs.

#### Remarks

This constructor does not decompress. See [aspose.zip.lz4.Lz4Archive.open](/zip/python-net/aspose.zip.lz4/lz4archive/#member-open-4ef9083ee407a24c2366) method for decompressing.

<a id="member-__init__-b819d177ae3ee33bdd47"></a>

### `Lz4Archive(path: str | os.PathLike[str], load_options: aspose.zip.lz4.Lz4LoadOptions | None = None, /) -> None`

#### Parameters

`path` — The path to the archive file.

`load_options` — The options to load archive with.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`EOFError` — The file is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Data in the file has the wrong signature.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`OSError` — The file is already open.

#### Remarks

This constructor does not decompress. See [aspose.zip.lz4.Lz4Archive.open](/zip/python-net/aspose.zip.lz4/lz4archive/#member-open-4ef9083ee407a24c2366) method for decompressing.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>

### `name (read: str)`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, xz, z has name "File.bin" unless another name can be found in headers.

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`ValueError` — `destination` does not support writing.

`EOFError` — Source stream is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong bytes found while decoding.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — This LZ4 version is not supported.

`RuntimeError` — The archive is prepared for composition.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

Info of an extracted file.

#### Raises

`EOFError` — Source stream is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong bytes found while decoding.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — This LZ4 version is not supported.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — The archive is prepared for composition.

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

`EOFError` — Source stream is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong bytes found while initialize decoding.

`RuntimeError` — The archive is prepared for composition.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>

### `open() -> typing.BinaryIO`

#### Returns

The stream that represents the contents of the archive.

#### Raises

`EOFError` — Source stream is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong bytes found while initialize decoding.

`RuntimeError` — The archive is prepared for composition.

`RuntimeError` — Archive has been disposed and cannot be used.

`OSError` — An I/O error occurs.

#### Remarks

Read from the stream to get the original content of a file. See examples section.

<a id="member-save"></a><a id="member-save-63cc3953d29401b0f760"></a>

### `save(output: typing.BinaryIO, /) -> None`

#### Parameters

`output` — Destination stream.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable.

`RuntimeError` — The archive is prepared for extraction. - or - Source was not supplied.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the compression is canceled via the provided cancellation token.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

`output` must be seekable.

<a id="member-save-7a87642dedb88999c864"></a>

### `save(destination_file_name: str | os.PathLike[str], /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

#### Raises

`ValueError` — `destination_file_name` is null.

`ValueError` — The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `destination_file_name` is denied.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `destination_file_name` contains a colon (:) in the middle of the string.

`RuntimeError` — The archive is prepared for extraction.

`RuntimeError` — Archive has been disposed and cannot be used.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`FileNotFoundError` — The file specified in `destination_file_name` was not found.

`OSError` — An I/O error occurred while opening the file.

<a id="member-set_source"></a><a id="member-set_source-1d814dd30180879896e8"></a>

### `set_source(tar_archive: aspose.zip.tar.TarArchive, format: aspose.zip.tar.TarFormat = aspose.zip.tar.TarFormat.US_TAR, /) -> None`

#### Parameters

`tar_archive` — Tar archive to be compressed.

`format` — Defines tar header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — This archive is prepared for extraction.

#### Remarks

Use this method to compose joint tar.lz4 archive.

<a id="member-set_source-1820724610f8e597102b"></a>

### `set_source(source: typing.BinaryIO, /) -> None`

#### Parameters

`source` — The input stream for the archive.

#### Raises

`RuntimeError` — The archive is prepared for extraction.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-set_source-37834c71ad3448bd12a2"></a>

### `set_source(path: str | os.PathLike[str], /) -> None`

#### Parameters

`path` — Path to file to be compressed.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`RuntimeError` — This archive is prepared for extraction.

`RuntimeError` — Archive has been disposed and cannot be used.

### See Also

* namespace [aspose.zip.lz4](/zip/python-net/aspose.zip.lz4/)
* assembly [Aspose.Zip](/zip/python-net/)

