---
title: AppleArchiveEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.apple/applearchiveentry/
---

## AppleArchiveEntry class

Represents a filesystem entry within an [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/).

**Inheritance:** [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The AppleArchiveEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-is_directory"></a><a id="member-is_directory-926d2d7b03c65cc88e2c"></a>`is_directory (read: bool)`|Gets a value indicating whether the entry represents a directory.|
|<a id="member-is_symbolic_link"></a><a id="member-is_symbolic_link-2a171b53178f815592d7"></a>`is_symbolic_link (read: bool)`|Gets a value indicating whether the entry represents a symbolic link.|
|[`length (read: int \| None)`](#member-length-2d198c546e45ede7d613)|Gets the uncompressed length of the entry in bytes.|
|[`name (read: str)`](#member-name-c35e26ded0ecf5a176f1)|Gets the path of the entry inside the archive.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`open() -> typing.BinaryIO`](#member-open-4ef9083ee407a24c2366)|Opens the entry for extraction and provides a stream with the entry content.|

<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>

### `length (read: int | None)`

#### Remarks

For directory entries the value is zero. For entries created from a non-seekable source stream the length can be unknown.

<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>

### `name (read: str)`

#### Remarks

The value is the archive path recorded for the entry. Directory entries usually end with System.IO.Path.AltDirectorySeparatorChar.

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`ValueError` — `destination` is `null`.

`ValueError` — `destination` does not support writing.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The checksum or digest stored for the entry does not match the extracted data.

`RuntimeError` — The entry belongs to an archive prepared for composition, or the entry data cannot be opened from a non-seekable archive stream.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — The entry belongs to a solid Apple Archive or uses an unsupported compression method.

`RuntimeError` — The source stream has been disposed.

`OSError` — An I/O error occurs.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

The file info of a composed file.

#### Raises

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The checksum or digest stored for the entry does not match the extracted data.

`RuntimeError` — The entry belongs to an archive prepared for composition, or the entry data cannot be opened from a non-seekable archive stream.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — The entry belongs to a solid Apple Archive or uses an unsupported compression method.

`RuntimeError` — The source stream has been disposed.

`OSError` — An I/O error occurs.

<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>

### `open() -> typing.BinaryIO`

#### Returns

A readable stream that contains the extracted entry data.

#### Raises

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — The entry belongs to a solid Apple Archive or uses an unsupported compression method.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The checksum or digest stored for the entry does not match the extracted data.

`RuntimeError` — The entry belongs to an archive prepared for composition, or the entry data cannot be opened from a non-seekable archive stream.

`RuntimeError` — The source stream has been disposed.

`OSError` — An I/O error occurs.

#### Remarks

Read from the returned stream to obtain the original entry content. If the archive contains checksum fields, the checksum is verified while the returned stream is read.

### Remarks

An instance of this class can represent a regular file, directory, or symbolic link parsed from an existing Apple Archive, or a file or directory added to an archive being composed.

### See Also

* namespace [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* assembly [Aspose.Zip](/zip/python-net/)

