---
title: LzipArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lzip/lziparchive/
---

## LzipArchive class

This class represents a Lzip archive file. Use it to compose or extract Lzip archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The LzipArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`LzipArchive(settings: aspose.zip.lzip.LzipArchiveSettings \| None = None, /) -> None`](#member-__init__-1a22e7ec7bd3371995e3)|Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/).|
|[`LzipArchive(source_stream: typing.BinaryIO, options: aspose.zip.lzip.LzipLoadOptions \| None = None, /) -> None`](#member-__init__-a8bafebbfaba357706fc)|Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/) class prepared for decompressing.|
|[`LzipArchive(path: str \| os.PathLike[str], options: aspose.zip.lzip.LzipLoadOptions \| None = None, /) -> None`](#member-__init__-0846936e29de1ab447fd)|Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|[`name (read: str)`](#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry.|
|[`settings (read: aspose.zip.lzip.LzipArchiveSettings)`](#member-settings-2a05f292594c69efcee1)|Gets the setting of particular lzip archive.|
|[`uncompressed_size (read: int)`](#member-uncompressed_size-07c6c5de087a1e5fa2a0)|Uncompressed size of the file data in bytes.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts lzip archive to a stream.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts content of the archive to the directory provided.|
|[`save(output_stream: typing.BinaryIO, /) -> None`](#member-save-0ba7a225088637859f5a)|Saves lzip archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], /) -> None`](#member-save-7a87642dedb88999c864)|Saves lzip archive to destination file provided.|
|[`set_source(source: typing.BinaryIO, /) -> None`](#member-set_source-1820724610f8e597102b)|Sets the content to be compressed within the archive.|
|[`set_source(path: str \| os.PathLike[str], /) -> None`](#member-set_source-37834c71ad3448bd12a2)|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-b0477a1d7c92688a0447"></a>`__enter__() -> aspose.zip.lzip.LzipArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-1a22e7ec7bd3371995e3"></a>

### `LzipArchive(settings: aspose.zip.lzip.LzipArchiveSettings | None = None, /) -> None`

#### Parameters

`settings` — Setting of particular lzip archive with definition of dictionary size.

<a id="member-__init__-a8bafebbfaba357706fc"></a>

### `LzipArchive(source_stream: typing.BinaryIO, options: aspose.zip.lzip.LzipLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`options` — Options to load the archive with.

#### Raises

`ValueError` — `source_stream` is not seekable.

`ValueError` — `source_stream` is null.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Headers do not match lzip type of archive.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

`OSError` — An I/O error occurs.

#### Remarks

This constructor does not decompress. See [aspose.zip.lzip.LzipArchive.extract](/zip/python-net/aspose.zip.lzip/lziparchive/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-__init__-0846936e29de1ab447fd"></a>

### `LzipArchive(path: str | os.PathLike[str], options: aspose.zip.lzip.LzipLoadOptions | None = None, /) -> None`

#### Parameters

`path` — Path to the source of the archive.

`options` — Options to load the archive with.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Headers do not match lzip type of archive.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

This constructor does not decompress. See [aspose.zip.lzip.LzipArchive.extract](/zip/python-net/aspose.zip.lzip/lziparchive/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>

### `name (read: str)`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, xz, z has name "File.bin" unless another name can be found in headers.

<a id="member-settings"></a><a id="member-settings-2a05f292594c69efcee1"></a>

### `settings (read: aspose.zip.lzip.LzipArchiveSettings)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>

### `uncompressed_size (read: int)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-extract"></a><a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

System.IO.FileInfo instance containing extracted data.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

<a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Stream for storing decompressed data.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — Archive headers and service information were not read.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Error in data in header or checksum.

`ValueError` — Destination stream is null.

`ValueError` — Destination stream does not support writing.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `arg0` is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — `arg0` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-save"></a><a id="member-save-0ba7a225088637859f5a"></a>

### `save(output_stream: typing.BinaryIO, /) -> None`

#### Parameters

`output_stream` — Destination stream.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `output_stream` does not support seeking.

`ValueError` — `output_stream` is null.

`OSError` — An I/O error occurs.

#### Remarks

`output_stream` must be seekable.

<a id="member-save-7a87642dedb88999c864"></a>

### `save(destination_file_name: str | os.PathLike[str], /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `destination_file_name` is null.

`ValueError` — The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `destination_file_name` is denied.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `destination_file_name` contains a colon (:) in the middle of the string.

`OSError` — An I/O error occurred while opening the file.

<a id="member-set_source"></a><a id="member-set_source-1820724610f8e597102b"></a>

### `set_source(source: typing.BinaryIO, /) -> None`

#### Parameters

`source` — The input stream for the archive.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — The `source` stream is unseekable.

<a id="member-set_source-37834c71ad3448bd12a2"></a>

### `set_source(path: str | os.PathLike[str], /) -> None`

#### Parameters

`path` — Path to file to be compressed.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`OSError` — The file is already open.

### See Also

* namespace [aspose.zip.lzip](/zip/python-net/aspose.zip.lzip/)
* assembly [Aspose.Zip](/zip/python-net/)

