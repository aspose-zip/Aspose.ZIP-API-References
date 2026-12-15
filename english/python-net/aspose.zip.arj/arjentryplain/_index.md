---
title: ArjEntryPlain
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.arj/arjentryplain/
---

## ArjEntryPlain class

Represents a single file within ARJ archive.

**Inheritance:** [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The ArjEntryPlain type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-compressed_size"></a><a id="member-compressed_size-bf6eec9aca3cc05df0ab"></a>`compressed_size (read: int)`|Gets the size of a compressed file.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry within the archive.|
|<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>`uncompressed_size (read: int)`|Gets size of an original file.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`ValueError` — `destination` does not support writing.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Checksum mismatch for headers or data. - or - Archive is corrupted.

`NotImplementedError` — Entry compressed with method 4.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Thrown if the archive has been disposed.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

The file info of a composed file.

#### Raises

`ValueError` — `path` is null or empty.

`RuntimeError` — Thrown if the archive has been disposed.

`FileNotFoundError` — The file is not found.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Checksum mismatch for headers or data. - or - Archive is corrupted.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`NotImplementedError` — Entry compressed with method 4.

### See Also

* namespace [aspose.zip.arj](/zip/python-net/aspose.zip.arj/)
* assembly [Aspose.Zip](/zip/python-net/)

