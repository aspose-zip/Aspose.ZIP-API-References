---
title: XzArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.xz/xzarchive/
---

## XzArchive class

This class represents xz archive file. Use it to compose and extract xz archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The XzArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`XzArchive(settings: aspose.zip.xz.settings.XzArchiveSettings \| None = None, /) -> None`](#member-__init__-b1b618434a3687609774)|Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class and composes the archive in xz format.|
|[`XzArchive(source: typing.BinaryIO, options: aspose.zip.xz.settings.XzLoadOptions \| None = None, /) -> None`](#member-__init__-9bba4847d4f0a7b1e14e)|Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class prepared for decompressing.|
|[`XzArchive(path: str \| os.PathLike[str], options: aspose.zip.xz.settings.XzLoadOptions \| None = None, /) -> None`](#member-__init__-d3d42b6cdc110754f0bd)|Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|[`name (read: str)`](#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry.|
|[`uncompressed_size (read: int)`](#member-uncompressed_size-07c6c5de087a1e5fa2a0)|Uncompressed size of the file data in bytes.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts xz archive to a stream.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts xz archive to a file by path.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts content of the archive to the directory provided.|
|[`save(output: typing.BinaryIO, /) -> None`](#member-save-63cc3953d29401b0f760)|Saves xz archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], /) -> None`](#member-save-7a87642dedb88999c864)|Saves xz archive to the destination file provided.|
|[`set_source(source: typing.BinaryIO, /) -> None`](#member-set_source-1820724610f8e597102b)|Sets the content to be compressed within the archive.|
|[`set_source(source_path: str \| os.PathLike[str], /) -> None`](#member-set_source-d1995d017600f603bb70)|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-c280a3225ce8c28160c2"></a>`__enter__() -> aspose.zip.xz.XzArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-b1b618434a3687609774"></a>

### `XzArchive(settings: aspose.zip.xz.settings.XzArchiveSettings | None = None, /) -> None`

#### Parameters

`settings` — Set of setting particular xz archive: dictionary size, block size, check type.

<a id="member-__init__-9bba4847d4f0a7b1e14e"></a>

### `XzArchive(source: typing.BinaryIO, options: aspose.zip.xz.settings.XzLoadOptions | None = None, /) -> None`

#### Parameters

`source` — The source of the archive.

`options` — Options to load the archive with.

#### Raises

`ValueError` — `source` is not seekable.

`ValueError` — `source` is null.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

`OSError` — An I/O error occurs.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The data is invalid or corrupted.

#### Remarks

This constructor does not decompress. See [aspose.zip.xz.XzArchive.extract](/zip/python-net/aspose.zip.xz/xzarchive/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-__init__-d3d42b6cdc110754f0bd"></a>

### `XzArchive(path: str | os.PathLike[str], options: aspose.zip.xz.settings.XzLoadOptions | None = None, /) -> None`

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

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

#### Remarks

This constructor does not decompress. See [aspose.zip.xz.XzArchive.extract](/zip/python-net/aspose.zip.xz/xzarchive/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>

### `name (read: str)`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, xz, z has name "File.bin" unless another name can be found in headers.

<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>

### `uncompressed_size (read: int)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Stream for storing decompressed data.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — Archive headers and service information were not read.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — Path to file which will store decompressed data.

#### Returns

System.IO.FileInfo instance containing extracted data.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — Archive headers and service information were not read.

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The data is invalid or corrupted.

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

<a id="member-save"></a><a id="member-save-63cc3953d29401b0f760"></a>

### `save(output: typing.BinaryIO, /) -> None`

#### Parameters

`output` — Destination stream.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `output` does not support seeking.

`ValueError` — `output` is null.

#### Remarks

`output` must be seekable.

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

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

<a id="member-set_source"></a><a id="member-set_source-1820724610f8e597102b"></a>

### `set_source(source: typing.BinaryIO, /) -> None`

#### Parameters

`source` — The input stream for the archive.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — The `source` stream is unseekable.

<a id="member-set_source-d1995d017600f603bb70"></a>

### `set_source(source_path: str | os.PathLike[str], /) -> None`

#### Parameters

`source_path` — Path to file which will be opened as input stream.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `source_path` is null.

`ValueError` — The `source_path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `source_path` is denied.

`OSError` — The specified `source_path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `source_path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`OSError` — The file is already open.

### See Also

* namespace [aspose.zip.xz](/zip/python-net/aspose.zip.xz/)
* assembly [Aspose.Zip](/zip/python-net/)

