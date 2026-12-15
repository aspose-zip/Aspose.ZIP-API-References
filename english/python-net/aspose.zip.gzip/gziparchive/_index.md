---
title: GzipArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.gzip/gziparchive/
---

## GzipArchive class

This class represents a gzip archive file. Use it to compose or extract gzip archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The GzipArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-904e78e646381a39e915"></a>`GzipArchive() -> None`|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for compressing.|
|[`GzipArchive(source_stream: typing.BinaryIO, options: aspose.zip.gzip.GzipLoadOptions, /) -> None`](#member-__init__-abc142f2cf590bbbdade)|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.|
|[`GzipArchive(source_stream: typing.BinaryIO, parse_header: bool = False, /) -> None`](#member-__init__-2dde23cd733dbe21533a)|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.|
|[`GzipArchive(path: str \| os.PathLike[str], options: aspose.zip.gzip.GzipLoadOptions, /) -> None`](#member-__init__-ba42df61c65028e25d8a)|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.|
|[`GzipArchive(path: str \| os.PathLike[str], parse_header: bool = False, /) -> None`](#member-__init__-5526c7c4d2eaf566f2b0)|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|[`name (read: str)`](#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry.|
|[`uncompressed_size (read: int)`](#member-uncompressed_size-07c6c5de087a1e5fa2a0)|Gets size of an original file.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the archive to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the archive to the file by path.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts content of the archive to the directory provided.|
|[`open() -> typing.BinaryIO`](#member-open-4ef9083ee407a24c2366)|Opens the archive for extraction and provides a stream with archive content.|
|[`save(output_stream: typing.BinaryIO, /) -> None`](#member-save-0ba7a225088637859f5a)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], /) -> None`](#member-save-7a87642dedb88999c864)|Saves archive to the destination file provided.|
|[`set_source(tar_archive: aspose.zip.tar.TarArchive, /) -> None`](#member-set_source-c09bcbec730431122507)|Sets the content to be compressed within the archive.|
|[`set_source(source: typing.BinaryIO, /) -> None`](#member-set_source-1820724610f8e597102b)|Sets the content to be compressed within the archive.|
|[`set_source(path: str \| os.PathLike[str], /) -> None`](#member-set_source-37834c71ad3448bd12a2)|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-8b58c2d73bd2250a44d1"></a>`__enter__() -> aspose.zip.gzip.GzipArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-abc142f2cf590bbbdade"></a>

### `GzipArchive(source_stream: typing.BinaryIO, options: aspose.zip.gzip.GzipLoadOptions, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`options` — Options to load the archive with.

#### Raises

`ValueError` — `source_stream` is null.

`EOFError` — `source_stream` is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The `source_stream` has wrong signature.

`RuntimeError` — Thrown if the source stream has been disposed.

#### Remarks

This constructor does not decompress. See [aspose.zip.gzip.GzipArchive.open](/zip/python-net/aspose.zip.gzip/gziparchive/#member-open-4ef9083ee407a24c2366) method for decompressing.

<a id="member-__init__-2dde23cd733dbe21533a"></a>

### `GzipArchive(source_stream: typing.BinaryIO, parse_header: bool = False, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`parse_header` — Whether to parse stream header to figure out properties, including name. Makes sense for seekable stream only.

#### Raises

`ValueError` — `source_stream` is null.

`EOFError` — `source_stream` is too short.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The `source_stream` has wrong signature.

`RuntimeError` — Thrown if the source stream has been disposed.

#### Remarks

This constructor does not decompress. See [aspose.zip.gzip.GzipArchive.open](/zip/python-net/aspose.zip.gzip/gziparchive/#member-open-4ef9083ee407a24c2366) method for decompressing.

<a id="member-__init__-ba42df61c65028e25d8a"></a>

### `GzipArchive(path: str | os.PathLike[str], options: aspose.zip.gzip.GzipLoadOptions, /) -> None`

#### Parameters

`path` — The path to the archive file.

`options` — Options to load the archive with.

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

This constructor does not decompress. See [aspose.zip.gzip.GzipArchive.open](/zip/python-net/aspose.zip.gzip/gziparchive/#member-open-4ef9083ee407a24c2366) method for decompressing.

<a id="member-__init__-5526c7c4d2eaf566f2b0"></a>

### `GzipArchive(path: str | os.PathLike[str], parse_header: bool = False, /) -> None`

#### Parameters

`path` — The path to the archive file.

`parse_header` — Whether to parse stream header to figure out properties, including name. Makes sense for seekable stream only.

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

This constructor does not decompress. See [aspose.zip.gzip.GzipArchive.open](/zip/python-net/aspose.zip.gzip/gziparchive/#member-open-4ef9083ee407a24c2366) method for decompressing.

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

#### Remarks

During decompression, this property may contain incorrect size. If the uncompressed file size exceeds 4GB, this property will give a wrong value due to the 32-bit limit in header.

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`ValueError` — `destination` does not support writing.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Stream is corrupted and does not contain valid data.

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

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

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — `arg0` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive entry name does not resolve to a file inside the extraction directory.

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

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

<a id="member-save"></a><a id="member-save-0ba7a225088637859f5a"></a>

### `save(output_stream: typing.BinaryIO, /) -> None`

#### Parameters

`output_stream` — Destination stream.

#### Raises

`ValueError` — `output_stream` is not writable.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — Source has not been supplied.

#### Remarks

`output_stream` must be writable.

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

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — Source has not been supplied.

<a id="member-set_source"></a><a id="member-set_source-c09bcbec730431122507"></a>

### `set_source(tar_archive: aspose.zip.tar.TarArchive, /) -> None`

#### Parameters

`tar_archive` — Tar archive to be compressed.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

Use this method to compose joint tar.gz archive.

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

Gzip compression algorithm is based on the DEFLATE algorithm, which is a combination of LZ77 and Huffman coding.

### See Also

* namespace [aspose.zip.gzip](/zip/python-net/aspose.zip.gzip/)
* assembly [Aspose.Zip](/zip/python-net/)

