---
title: WimArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.wim/wimarchive/
---

## WimArchive class

This class represents a wim archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The WimArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`WimArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.wim.WimLoadOptions \| None = None, /) -> None`](#member-__init__-3ecc3f8df2856d330082)|Initializes a new instance of the [WimArchive](/zip/python-net/aspose.zip.wim/wimarchive/) class and composes an entry list can be extracted from the archive.|
|[`WimArchive(path: str \| os.PathLike[str], load_options: aspose.zip.wim.WimLoadOptions \| None = None, /) -> None`](#member-__init__-1d3324b840b436657a3f)|Initializes a new instance of the [WimArchive](/zip/python-net/aspose.zip.wim/wimarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|[`boot_image_index (read: int)`](#member-boot_image_index-f39974cc0a93d73f9e77)|Gets the (zero-based) index of the bootable image.|
|[`entries (read: typing.Sequence[aspose.zip.wim.WimEntry])`](#member-entries-b7447fbba04bde0a80cf)|Gets entries of [WimEntry](/zip/python-net/aspose.zip.wim/wimentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|[`file_format_version (read: int)`](#member-file_format_version-0b22e44715c8062edbae)|Gets the version of the file format.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|[`guid (read: uuid.UUID)`](#member-guid-9963d31f4433096b1bb7)|Gets the identifying GUID for the archive.|
|[`images (read: typing.Sequence[aspose.zip.wim.WimImage])`](#member-images-80f2ffe80cec02e3f59f)|Gets entries of [WimImage](/zip/python-net/aspose.zip.wim/wimimage/) type constituting the archive.|
|[`manifest (read: str)`](#member-manifest-f4e08f319ce15194f855)|Gets the embedded manifest describing the file and the contained images.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts the archive to the file by path.|
|<a id="member-__enter__"></a><a id="member-__enter__-41074b0f2c65d7ad6711"></a>`__enter__() -> aspose.zip.wim.WimArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-3ecc3f8df2856d330082"></a>

### `WimArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.wim.WimLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive. It must be seekable.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `source_stream` is null.

`ValueError` — `source_stream` is not seekable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — `source_stream` is not valid wim archive.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — Header indicates multipart archive.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.wim.WimFileEntry.open](/zip/python-net/aspose.zip.wim/wimfileentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-__init__-1d3324b840b436657a3f"></a>

### `WimArchive(path: str | os.PathLike[str], load_options: aspose.zip.wim.WimLoadOptions | None = None, /) -> None`

#### Parameters

`path` — The path to the archive file.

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

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Header indicates multipart archive.

#### Remarks

This constructor does not unpack any entry. See [aspose.zip.wim.WimFileEntry.open](/zip/python-net/aspose.zip.wim/wimfileentry/#member-open-4ef9083ee407a24c2366) method for unpacking.

<a id="member-boot_image_index"></a><a id="member-boot_image_index-f39974cc0a93d73f9e77"></a>

### `boot_image_index (read: int)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-entries"></a><a id="member-entries-b7447fbba04bde0a80cf"></a>

### `entries (read: typing.Sequence[aspose.zip.wim.WimEntry])`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-file_format_version"></a><a id="member-file_format_version-0b22e44715c8062edbae"></a>

### `file_format_version (read: int)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-guid"></a><a id="member-guid-9963d31f4433096b1bb7"></a>

### `guid (read: uuid.UUID)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-images"></a><a id="member-images-80f2ffe80cec02e3f59f"></a>

### `images (read: typing.Sequence[aspose.zip.wim.WimImage])`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-manifest"></a><a id="member-manifest-f4e08f319ce15194f855"></a>

### `manifest (read: str)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `arg0` is null

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\") - or - WIM archive is multi-part.

`ValueError` — path is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

### See Also

* namespace [aspose.zip.wim](/zip/python-net/aspose.zip.wim/)
* assembly [Aspose.Zip](/zip/python-net/)

