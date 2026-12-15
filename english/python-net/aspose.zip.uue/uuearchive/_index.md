---
title: UueArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.uue/uuearchive/
---

## UueArchive class

This class represents uuencoded file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The UueArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-b27ab29cd4fdf9aa441a"></a>`UueArchive() -> None`|Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class prepared for encoding.|
|[`UueArchive(source_stream: typing.BinaryIO, /) -> None`](#member-__init__-4e75064c7ebe7ed6bcc2)|Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class prepared for decoding.|
|[`UueArchive(path: str \| os.PathLike[str], /) -> None`](#member-__init__-1b7b370ef9a4ade71e8a)|Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class.|
### Properties
| Name | Description |
| :- | :- |
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|[`name (read: str)`](#member-name-c35e26ded0ecf5a176f1)|Name of the original file.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the archive to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the archive to the file by path.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts content of the archive to the directory provided.|
|[`open() -> typing.BinaryIO`](#member-open-4ef9083ee407a24c2366)|Opens the archive for decoding and provides a stream with archive content.|
|[`save(output_stream: typing.BinaryIO, save_options: aspose.zip.uue.UueSaveOptions \| None = None, /) -> None`](#member-save-a70cdf33c895db5e232e)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.uue.UueSaveOptions \| None = None, /) -> None`](#member-save-4bc7623dd340050c8a2a)|Saves archive to a destination file provided.|
|[`set_source(source: typing.BinaryIO, /) -> None`](#member-set_source-1820724610f8e597102b)|Sets the content to be encoded within the archive.|
|[`set_source(path: str \| os.PathLike[str], /) -> None`](#member-set_source-37834c71ad3448bd12a2)|Sets the content to be encoded within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-59529edee8c440707447"></a>`__enter__() -> aspose.zip.uue.UueArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-4e75064c7ebe7ed6bcc2"></a>

### `UueArchive(source_stream: typing.BinaryIO, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

#### Remarks

This constructor does not decode. See [aspose.zip.uue.UueArchive.open](/zip/python-net/aspose.zip.uue/uuearchive/#member-open-4ef9083ee407a24c2366) method for decompressing.

<a id="member-__init__-1b7b370ef9a4ade71e8a"></a>

### `UueArchive(path: str | os.PathLike[str], /) -> None`

#### Parameters

`path` — The path to the archive file.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`OSError` — The file is already open.

#### Remarks

This constructor does not decompress. See [aspose.zip.uue.UueArchive.open](/zip/python-net/aspose.zip.uue/uuearchive/#member-open-4ef9083ee407a24c2366) method for decompressing.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>

### `name (read: str)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `destination` does not support writing.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

Info of the extracted file.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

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

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive entry name does not resolve to a file inside the extraction directory.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>

### `open() -> typing.BinaryIO`

#### Returns

The stream that represents the contents of the archive.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

Read from the stream to get the original content of a file. See examples section.

<a id="member-save"></a><a id="member-save-a70cdf33c895db5e232e"></a>

### `save(output_stream: typing.BinaryIO, save_options: aspose.zip.uue.UueSaveOptions | None = None, /) -> None`

#### Parameters

`output_stream` — Destination stream.

`save_options` — Options for the archive saving.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — The source of data to be archived has not been provided.

`ValueError` — `output_stream` is not writable.

`PermissionError` — File source is read-only or is a directory.

`FileNotFoundError` — The specified file source path is invalid, such as being on an unmapped drive.

`OSError` — The File source is already open.

#### Remarks

`output_stream` must be writable.

<a id="member-save-4bc7623dd340050c8a2a"></a>

### `save(destination_file_name: str | os.PathLike[str], save_options: aspose.zip.uue.UueSaveOptions | None = None, /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`save_options` — Options for the archive saving.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `destination_file_name` is null.

`ValueError` — The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `destination_file_name` is denied.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `destination_file_name` contains a colon (:) in the middle of the string.

`RuntimeError` — The source of data to be archived has not been provided.

<a id="member-set_source"></a><a id="member-set_source-1820724610f8e597102b"></a>

### `set_source(source: typing.BinaryIO, /) -> None`

#### Parameters

`source` — The input stream for the archive.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-set_source-37834c71ad3448bd12a2"></a>

### `set_source(path: str | os.PathLike[str], /) -> None`

#### Parameters

`path` — Path to file to be encoded.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

### See Also

* namespace [aspose.zip.uue](/zip/python-net/aspose.zip.uue/)
* assembly [Aspose.Zip](/zip/python-net/)

