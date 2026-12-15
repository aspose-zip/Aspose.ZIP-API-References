---
title: ComHelper
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip/comhelper/
---

## ComHelper class

Provides methods for COM clients to load archives into Aspose.Zip.

The ComHelper type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-18d9eb1f9d24197b718c"></a>`ComHelper() -> None`|Initializes a new instance of this class.|
### Methods
| Name | Description |
| :- | :- |
|[`open_bzip2(stream: typing.BinaryIO, /) -> aspose.zip.bzip2.Bzip2Archive`](#member-open_bzip2-f3ada60205b5a336f8aa)|Allows a COM application to load a bzip2 archive from a stream.|
|[`open_bzip2(file_name: str \| os.PathLike[str], /) -> aspose.zip.bzip2.Bzip2Archive`](#member-open_bzip2-57be822de3fe7e4420a5)|Allows a COM application to load a bzip2 archive from a file.|
|[`open_gzip(stream: typing.BinaryIO, /) -> aspose.zip.gzip.GzipArchive`](#member-open_gzip-e708773f37abc2f8cd16)|Allows a COM application to load a gzip archive from a stream.|
|[`open_gzip(file_name: str \| os.PathLike[str], /) -> aspose.zip.gzip.GzipArchive`](#member-open_gzip-326d921aed4402f6da53)|Allows a COM application to load a gzip archive from a file.|
|[`open_rar(stream: typing.BinaryIO, /) -> aspose.zip.rar.RarArchive`](#member-open_rar-3d2b57e543bd1e3a9516)|Allows a COM application to load a rar archive from a stream.|
|[`open_rar(file_name: str \| os.PathLike[str], /) -> aspose.zip.rar.RarArchive`](#member-open_rar-e11b42a1e5a1ca03c722)|Allows a COM application to load a rar archive from a file.|
|[`open_zip(stream: typing.BinaryIO, /) -> aspose.zip.Archive`](#member-open_zip-1765d13cd37d07699691)|Allows a COM application to load a ZIP archive from a stream.|
|[`open_zip(file_name: str \| os.PathLike[str], /) -> aspose.zip.Archive`](#member-open_zip-0520d8b8e0a7d02a2873)|Allows a COM application to load a ZIP archive from a file.|

<a id="member-open_bzip2"></a><a id="member-open_bzip2-f3ada60205b5a336f8aa"></a>

### `open_bzip2(stream: typing.BinaryIO, /) -> aspose.zip.bzip2.Bzip2Archive`

#### Parameters

`stream` — A .NET stream object that contains the archive to load.

#### Returns

A [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) object that represents the archive.

#### Raises

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong signature bytes.

<a id="member-open_bzip2-57be822de3fe7e4420a5"></a>

### `open_bzip2(file_name: str | os.PathLike[str], /) -> aspose.zip.bzip2.Bzip2Archive`

#### Parameters

`file_name` — Filename of the archive to load.

#### Returns

A [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) object that represents the archive.

#### Raises

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`ValueError` — The file name is empty, contains only white spaces, or contains invalid characters.

`ValueError` — `file_name` is `null`.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong signature bytes.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — Access to `file_name` is denied.

<a id="member-open_gzip"></a><a id="member-open_gzip-e708773f37abc2f8cd16"></a>

### `open_gzip(stream: typing.BinaryIO, /) -> aspose.zip.gzip.GzipArchive`

#### Parameters

`stream` — A .NET stream object that contains the archive to load.

#### Returns

A [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) object that represents the archive.

#### Raises

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`ValueError` — Thrown when an `stream` is null.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

<a id="member-open_gzip-326d921aed4402f6da53"></a>

### `open_gzip(file_name: str | os.PathLike[str], /) -> aspose.zip.gzip.GzipArchive`

#### Parameters

`file_name` — Filename of the archive to load.

#### Returns

A [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) object that represents the archive.

#### Raises

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`ValueError` — The file name is empty, contains only white spaces, or contains invalid characters.

`ValueError` — `file_name` is `null`.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — Access to `file_name` is denied.

<a id="member-open_rar"></a><a id="member-open_rar-3d2b57e543bd1e3a9516"></a>

### `open_rar(stream: typing.BinaryIO, /) -> aspose.zip.rar.RarArchive`

#### Parameters

`stream` — A .NET stream object that contains the archive to load.

#### Returns

A [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) object that represents the archive.

#### Raises

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

<a id="member-open_rar-e11b42a1e5a1ca03c722"></a>

### `open_rar(file_name: str | os.PathLike[str], /) -> aspose.zip.rar.RarArchive`

#### Parameters

`file_name` — Filename of the archive to load.

#### Returns

A [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) object that represents the archive.

#### Raises

`ValueError` — The file name is empty, contains only white spaces, or contains invalid characters.

`ValueError` — `file_name` is `null`.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Thrown when the data is invalid or corrupted.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — Access to `file_name` is denied.

<a id="member-open_zip"></a><a id="member-open_zip-1765d13cd37d07699691"></a>

### `open_zip(stream: typing.BinaryIO, /) -> aspose.zip.Archive`

#### Parameters

`stream` — A .NET stream object that contains the archive to load.

#### Returns

A [Archive](/zip/python-net/aspose.zip/archive/) object that represents the archive.

#### Raises

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

<a id="member-open_zip-0520d8b8e0a7d02a2873"></a>

### `open_zip(file_name: str | os.PathLike[str], /) -> aspose.zip.Archive`

#### Parameters

`file_name` — Filename of the archive to load.

#### Returns

A [Archive](/zip/python-net/aspose.zip/archive/) object that represents the archive.

#### Raises

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`ValueError` — The file name is empty, contains only white spaces, or contains invalid characters.

`ValueError` — `file_name` is `null`.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — Access to `file_name` is denied.

### Remarks

Use the ComHelper class to load an archive from a file or stream. Particular classes provide a default constructor to create a new archive and also provides overloaded constructors to load an archive from a file or stream. If you are using Aspose.Zip from a .NET application, you can use all the archive constructors directly, but if you are using Aspose.Zip from a COM application, only the default archive constructor is available.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

