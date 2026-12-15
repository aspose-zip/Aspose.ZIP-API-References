---
title: RarArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.rar/rararchive/
---

## RarArchive class

This class represents RAR archive file. Use it to extract RAR archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The RarArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`RarArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.rar.RarArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-583bf3302686df73d7dd)|Initializes a new instance of the [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) class and composes an entry list can be extracted from the archive.|
|[`RarArchive(path: str \| os.PathLike[str], load_options: aspose.zip.rar.RarArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-62c344e30d2a74a08075)|Initializes a new instance of the [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-e4bc74156e924d8b5bf6"></a>`entries (read: typing.Sequence[aspose.zip.rar.RarArchiveEntry])`|Gets entries of [RarArchiveEntry](/zip/python-net/aspose.zip.rar/rararchiveentry/) type constituting the rar archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(destination_directory: str \| os.PathLike[str], /) -> None`](#member-extract_to_directory-1c74f84d04012752393d)|Extracts all the files in the archive to the directory provided.|
|[`extract_to_directory(destination_directory: str \| os.PathLike[str], password: str \| None = None, /) -> None`](#member-extract_to_directory-10485c7a6e2bb0aff32b)|Extracts all the files in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-c205c5c59fd73eb7b287"></a>`__enter__() -> aspose.zip.rar.RarArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-583bf3302686df73d7dd"></a>

### `RarArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.rar.RarArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `source_stream` is not seekable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong signature for archive. - or - The file is not a RAR archive.

`RuntimeError` — Thrown when the stream has been disposed.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.rar.RarArchiveEntry.open](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-open-6f3acd7e75507ebcbcc4) method for decompressing.

<a id="member-__init__-62c344e30d2a74a08075"></a>

### `RarArchive(path: str | os.PathLike[str], load_options: aspose.zip.rar.RarArchiveLoadOptions | None = None, /) -> None`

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

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.rar.RarArchiveEntry.open](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-open-6f3acd7e75507ebcbcc4) method for decompressing.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-1c74f84d04012752393d"></a>

### `extract_to_directory(destination_directory: str | os.PathLike[str], /) -> None`

#### Parameters

`destination_directory` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — `destination_directory` is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — `destination_directory` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

If the directory does not exist, it will be created.

 

For extraction encrypted `RarArchive` use [aspose.zip.rar.RarArchiveLoadOptions.decryption\_password](/zip/python-net/aspose.zip.rar/rararchiveloadoptions/#member-decryption_password-73db77ccea8e871f1ce3)

<a id="member-extract_to_directory-10485c7a6e2bb0aff32b"></a>

### `extract_to_directory(destination_directory: str | os.PathLike[str], password: str | None = None, /) -> None`

#### Parameters

`destination_directory` — The path to the directory to place the extracted files in.

`password` — Optional password for decryption.

#### Raises

`ValueError` — `destination_directory` is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — `destination_directory` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

`RuntimeError` — Archive has been disposed and cannot be used.

#### Remarks

If the directory does not exist, it will be created.

### See Also

* namespace [aspose.zip.rar](/zip/python-net/aspose.zip.rar/)
* assembly [Aspose.Zip](/zip/python-net/)

