---
title: ZArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.z/zarchive/
---

## ZArchive class

This class represents a Z (compress) archive file. Use it to compose or extract Z archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The ZArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-5a899fea3ac4400c2abf"></a>`ZArchive() -> None`|Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for compressing.|
|[`ZArchive(source: typing.BinaryIO, load_options: aspose.zip.z.ZArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-50b3ca78c8b365618e0b)|Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for decompressing.|
|[`ZArchive(path: str \| os.PathLike[str], load_options: aspose.zip.z.ZArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-df070e33b2fe98bad1eb)|Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for decompressing.|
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
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts Z archive to a stream.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts Z archive to a file by path.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts content of the archive to the directory provided.|
|[`save(output: typing.BinaryIO, settings: aspose.zip.z.ZArchiveSaveOptions \| None = None, /) -> None`](#member-save-da77a7c9e40e00ca653b)|Saves xz archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], settings: aspose.zip.z.ZArchiveSaveOptions \| None = None, /) -> None`](#member-save-44355e5776b4fcee8a05)|Saves Z archive to the destination file provided.|
|[`set_source(source: typing.BinaryIO, /) -> None`](#member-set_source-1820724610f8e597102b)|Sets the content to be compressed within the archive.|
|[`set_source(source_path: str \| os.PathLike[str], /) -> None`](#member-set_source-d1995d017600f603bb70)|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-392d219cc395df6bcd4a"></a>`__enter__() -> aspose.zip.z.ZArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-50b3ca78c8b365618e0b"></a>

### `ZArchive(source: typing.BinaryIO, load_options: aspose.zip.z.ZArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`source` — The source of the archive.

`load_options` — The options to load archive with.

#### Raises

`ValueError` — `source` is not seekable.

`ValueError` — `source` is null.

#### Remarks

This constructor does not decompress. See [aspose.zip.z.ZArchive.extract](/zip/python-net/aspose.zip.z/zarchive/#member-extract-c3b66a25d8420f078968) method for decompressing.

<a id="member-__init__-df070e33b2fe98bad1eb"></a>

### `ZArchive(path: str | os.PathLike[str], load_options: aspose.zip.z.ZArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`path` — Path to the source of the archive.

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

#### Remarks

This constructor does not decompress. See [aspose.zip.z.ZArchive.extract](/zip/python-net/aspose.zip.z/zarchive/#member-extract-c3b66a25d8420f078968) method for decompressing.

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

`destination` — Stream for storing decompressed data.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Data cannot be decompressed.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — Path to file which will store decompressed data.

#### Returns

Info of an extracted file.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Data cannot be decompressed.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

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

<a id="member-save"></a><a id="member-save-da77a7c9e40e00ca653b"></a>

### `save(output: typing.BinaryIO, settings: aspose.zip.z.ZArchiveSaveOptions | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`settings` — Optional settings for archive composition.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `output` does not support seeking.

`ValueError` — `output` is null.

#### Remarks

`output` must be seekable.

<a id="member-save-44355e5776b4fcee8a05"></a>

### `save(destination_file_name: str | os.PathLike[str], settings: aspose.zip.z.ZArchiveSaveOptions | None = None, /) -> None`

#### Parameters

`destination_file_name` — +The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`settings` — Optional settings for archive composition.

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

<a id="member-set_source-d1995d017600f603bb70"></a>

### `set_source(source_path: str | os.PathLike[str], /) -> None`

#### Parameters

`source_path` — Path to file which will be opened as input stream.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `source_path` is null or empty string.

`ValueError` — The `source_path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `source_path` is denied.

`OSError` — The specified `source_path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `source_path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`OSError` — The file is already open.

### Remarks

See https://docs.fileformat.com/compression/z/

### See Also

* namespace [aspose.zip.z](/zip/python-net/aspose.zip.z/)
* assembly [Aspose.Zip](/zip/python-net/)

