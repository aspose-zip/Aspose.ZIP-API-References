---
title: AlzArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.alz/alzarchive/
---

## AlzArchive class

This class represents an ALZ archive file. Use it to extract alz archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The AlzArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`AlzArchive(stream: typing.BinaryIO, load_options: aspose.zip.alz.AlzArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-953743e9a0950edcd568)|Initializes a new instance of the [AlzArchive](/zip/python-net/aspose.zip.alz/alzarchive/) class from a stream.|
|[`AlzArchive(file_path: str \| os.PathLike[str], load_options: aspose.zip.alz.AlzArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-46a0958c16b693e881c6)|Initializes a new instance of the [AlzArchive](/zip/python-net/aspose.zip.alz/alzarchive/) class from a file path.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-bdf3f0f6219d520fe409"></a>`entries (read: typing.Sequence[aspose.zip.alz.AlzEntry])`|Gets the list of files in the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files and directories in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-f1dd4d1d29aaffaabfdf"></a>`__enter__() -> aspose.zip.alz.AlzArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-953743e9a0950edcd568"></a>

### `AlzArchive(stream: typing.BinaryIO, load_options: aspose.zip.alz.AlzArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`stream` — The ALZ archive stream. The stream must support reading and seeking.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — stream is null.

<a id="member-__init__-46a0958c16b693e881c6"></a>

### `AlzArchive(file_path: str | os.PathLike[str], load_options: aspose.zip.alz.AlzArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`file_path` — Path to the ALZ archive file.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — filePath is null.

`FileNotFoundError` — The file does not exist.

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

### See Also

* namespace [aspose.zip.alz](/zip/python-net/aspose.zip.alz/)
* assembly [Aspose.Zip](/zip/python-net/)

