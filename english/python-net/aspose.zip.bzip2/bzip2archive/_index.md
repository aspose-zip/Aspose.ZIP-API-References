---
title: Bzip2Archive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.bzip2/bzip2archive/
---

## Bzip2Archive class

This class represents bzip2 archive file. Use it to compose or extract bzip2 archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The Bzip2Archive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-a23e31762588d974e212"></a>`Bzip2Archive() -> None`|Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for compressing.|
|[`Bzip2Archive(source_stream: typing.BinaryIO, load_options: aspose.zip.bzip2.Bzip2LoadOptions \| None = None, /) -> None`](#member-__init__-d4c83b7fefc9f05f3498)|Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for decompressing.|
|[`Bzip2Archive(path: str \| os.PathLike[str], load_options: aspose.zip.bzip2.Bzip2LoadOptions \| None = None, /) -> None`](#member-__init__-8b95a8eb0c0581ddc3f5)|Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for decompressing.|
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
|[`save(output_stream: typing.BinaryIO, save_options: aspose.zip.bzip2.Bzip2SaveOptions \| None = None, /) -> None`](#member-save-adebc402a99736ed8ab1)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.bzip2.Bzip2SaveOptions \| None = None, /) -> None`](#member-save-328b1328fc19cbb3efbd)|Saves archive to a destination file provided.|
|[`set_source(cpio_archive: aspose.zip.cpio.CpioArchive, format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`](#member-set_source-461c321dcc898427ea86)|Sets the content to be compressed within the archive.|
|[`set_source(tar_archive: aspose.zip.tar.TarArchive, format: aspose.zip.tar.TarFormat = aspose.zip.tar.TarFormat.US_TAR, /) -> None`](#member-set_source-1d814dd30180879896e8)|Sets the content to be compressed within the archive.|
|[`set_source(source: typing.BinaryIO, /) -> None`](#member-set_source-1820724610f8e597102b)|Sets the content to be compressed within the archive.|
|[`set_source(path: str \| os.PathLike[str], /) -> None`](#member-set_source-37834c71ad3448bd12a2)|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-bf3ce0a744787a8b7f28"></a>`__enter__() -> aspose.zip.bzip2.Bzip2Archive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-d4c83b7fefc9f05f3498"></a>

### `Bzip2Archive(source_stream: typing.BinaryIO, load_options: aspose.zip.bzip2.Bzip2LoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`load_options` — The options to load archive with.

#### Raises

`EOFError` — Premature stream end.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong signature bytes.

`OSError` — An I/O error occurs.

`ValueError` — `source_stream` is null.

#### Remarks

This constructor does not decompress. See [aspose.zip.bzip2.Bzip2Archive.open](/zip/python-net/aspose.zip.bzip2/bzip2archive/#member-open-4ef9083ee407a24c2366) method for decompressing.

<a id="member-__init__-8b95a8eb0c0581ddc3f5"></a>

### `Bzip2Archive(path: str | os.PathLike[str], load_options: aspose.zip.bzip2.Bzip2LoadOptions | None = None, /) -> None`

#### Parameters

`path` — The path to the archive file.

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

`EOFError` — Premature stream end.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong signature bytes.

#### Remarks

This constructor does not decompress. See [aspose.zip.bzip2.Bzip2Archive.open](/zip/python-net/aspose.zip.bzip2/bzip2archive/#member-open-4ef9083ee407a24c2366) method for decompressing.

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

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

Info of the extracted file.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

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

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>

### `open() -> typing.BinaryIO`

#### Returns

The stream that represents the contents of the archive.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

Read from the stream to get the original content of the file. See examples section.

<a id="member-save"></a><a id="member-save-adebc402a99736ed8ab1"></a>

### `save(output_stream: typing.BinaryIO, save_options: aspose.zip.bzip2.Bzip2SaveOptions | None = None, /) -> None`

#### Parameters

`output_stream` — Destination stream.

`save_options` — Options for saving a bzip2 archive. If not specified, 900 Kb block size would be used.

#### Raises

`RuntimeError` — The source of data to be archived has not been provided.

`ValueError` — `output_stream` is not writable.

`PermissionError` — File source is read-only or is a directory.

`FileNotFoundError` — The specified file source path is invalid, such as being on an unmapped drive.

`OSError` — The File source is already open.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

`output_stream` must be writable.

<a id="member-save-328b1328fc19cbb3efbd"></a>

### `save(destination_file_name: str | os.PathLike[str], save_options: aspose.zip.bzip2.Bzip2SaveOptions | None = None, /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`save_options` — Options for saving a bzip2 archive. If not specified, 900 Kb block size would be used.

#### Raises

`ValueError` — `destination_file_name` is null.

`ValueError` — The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `destination_file_name` is denied.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `destination_file_name` contains a colon (:) in the middle of the string.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — The source of data to be archived has not been provided.

<a id="member-set_source"></a><a id="member-set_source-461c321dcc898427ea86"></a>

### `set_source(cpio_archive: aspose.zip.cpio.CpioArchive, format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`

#### Parameters

`cpio_archive` — Cpio archive to be compressed.

`format` — Defines cpio header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

Use this method to compose joint cpio.bz2 archive.

<a id="member-set_source-1d814dd30180879896e8"></a>

### `set_source(tar_archive: aspose.zip.tar.TarArchive, format: aspose.zip.tar.TarFormat = aspose.zip.tar.TarFormat.US_TAR, /) -> None`

#### Parameters

`tar_archive` — Tar archive to be compressed.

`format` — Defines tar header format.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

Use this method to compose joint tar.bz2 archive.

<a id="member-set_source-1820724610f8e597102b"></a>

### `set_source(source: typing.BinaryIO, /) -> None`

#### Parameters

`source` — The input stream for the archive.

#### Raises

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

`RuntimeError` — Archive has been disposed and cannot be used.

### Remarks

bzip2 compresses files using the Burrows-Wheeler block sorting text compression algorithm, and Huffman coding. See more: https://en.wikipedia.org/wiki/Bzip2

### See Also

* namespace [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* assembly [Aspose.Zip](/zip/python-net/)

