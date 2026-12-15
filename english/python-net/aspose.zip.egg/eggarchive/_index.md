---
title: EggArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.egg/eggarchive/
---

## EggArchive class

This class represents an EGG archive file. Use it to extract EGG archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The EggArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`EggArchive(stream: typing.BinaryIO, load_options: aspose.zip.egg.EggArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-4b51137ee541c33f1143)|Initializes a new instance of the [EggArchive](/zip/python-net/aspose.zip.egg/eggarchive/) class from a stream.|
|[`EggArchive(path: str \| os.PathLike[str], load_options: aspose.zip.egg.EggArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-1f8c12a3b23f6c4488b3)|Initializes a new instance of the [EggArchive](/zip/python-net/aspose.zip.egg/eggarchive/) class from a file path.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-comment"></a><a id="member-comment-1a320b65fe4acafac230"></a>`comment (read: str)`|Gets comment for the whole archive.|
|<a id="member-entries"></a><a id="member-entries-baac678218bbcddc3480"></a>`entries (read: typing.Sequence[aspose.zip.egg.EggEntry])`|Gets the list of files in the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts the archived files to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-5a403022274407473557"></a>`__enter__() -> aspose.zip.egg.EggArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-4b51137ee541c33f1143"></a>

### `EggArchive(stream: typing.BinaryIO, load_options: aspose.zip.egg.EggArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`stream` — The EGG archive stream. The stream must support reading and seeking.

`load_options` — Options to load the archive with.

#### Raises

`ValueError` — `stream` is null.

`ValueError` — `stream` is not readable and seekable.

<a id="member-__init__-1f8c12a3b23f6c4488b3"></a>

### `EggArchive(path: str | os.PathLike[str], load_options: aspose.zip.egg.EggArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`path` — Path to the EGG archive file.

`load_options` — Options to load the archive with.

#### Raises

`ValueError` — `path` is null.

`FileNotFoundError` — The file does not exist.The file is not found.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Remarks

If the directory does not exist, it will be created.

### See Also

* namespace [aspose.zip.egg](/zip/python-net/aspose.zip.egg/)
* assembly [Aspose.Zip](/zip/python-net/)

