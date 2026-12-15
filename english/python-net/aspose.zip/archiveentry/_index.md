---
title: ArchiveEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip/archiveentry/
---

## ArchiveEntry class

Represents single file within archive.

**Inheritance:** [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The ArchiveEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-comment"></a><a id="member-comment-1a320b65fe4acafac230"></a>`comment (read: str)`|Gets comment of the entry within archive.|
|<a id="member-compressed_size"></a><a id="member-compressed_size-bf6eec9aca3cc05df0ab"></a>`compressed_size (read: int)`|Gets size of the compressed file.|
|<a id="member-compression_settings"></a><a id="member-compression_settings-13779efed32ffb4d74de"></a>`compression_settings (read: aspose.zip.saving.CompressionSettings)`|Gets settings for compression or decompression.|
|[`data_source (read: typing.BinaryIO)`](#member-data_source-6df6e20b714e1c714551)|Source for the entry if the entry was added to the archive, not extracted.|
|<a id="member-is_directory"></a><a id="member-is_directory-926d2d7b03c65cc88e2c"></a>`is_directory (read: bool)`|Gets a value indicating whether the entry represents a directory.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|<a id="member-modification_time"></a><a id="member-modification_time-a8373f362625e2af3896"></a>`modification_time (read: datetime.datetime; write: datetime.datetime)`|Gets or sets last modified date and time.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry within the archive.|
|<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>`uncompressed_size (read: int)`|Gets size of the original file.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, password: str \| None = None, /) -> None`](#member-extract-a20fb18f6b82c2bbee5a)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], password: str \| None = None, /) -> pathlib.Path`](#member-extract-bddf154a91afd8821b0d)|Extracts the entry to the filesystem by the path provided.|
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`open(password: str \| None = None) -> typing.BinaryIO`](#member-open-6f3acd7e75507ebcbcc4)|Opens the entry for extraction and provides a stream with decompressed entry content.|
|<a id="member-__repr__"></a><a id="member-__repr__-614fd5bd7cb9c982df40"></a>`__repr__() -> str`|Returns a string representation of the object.|
### Events
| Name | Description |
| :- | :- |
|[`compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`](#member-compression_progressed-5d47e225cff8138f8470) ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream compressed.|
|[`extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressCancelEventArgs) -> None`](#member-extraction_progressed-72c4ec19e1f1a18e6e43) ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream extracted.|

<a id="member-data_source"></a><a id="member-data_source-6df6e20b714e1c714551"></a>

### `data_source (read: typing.BinaryIO)`

#### Remarks

Before assigned, the source is null. This source may be assigned within `Archive.Save` method in some cases.

<a id="member-extract"></a><a id="member-extract-a20fb18f6b82c2bbee5a"></a>

### `extract(destination: typing.BinaryIO, password: str | None = None, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

`password` — Optional password for decryption.

#### Raises

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Data is corrupted. -or- CRC or MAC verification failed for the entry.

`OSError` — The source is corrupted or not readable.

`ValueError` — `destination` does not support writing.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Thrown if the archive has been disposed.

<a id="member-extract-bddf154a91afd8821b0d"></a>

### `extract(path: str | os.PathLike[str], password: str | None = None, /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

`password` — Optional password for decryption.

#### Returns

The file info of the composed file.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Data is corrupted. -or- CRC or MAC verification failed for the entry.

`RuntimeError` — Thrown if the archive has been disposed.

<a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`ValueError` — `destination` does not support writing.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

#### Returns

System.IO.FileInfo instance containing extracted data.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

<a id="member-open"></a><a id="member-open-6f3acd7e75507ebcbcc4"></a>

### `open(password: str | None = None) -> typing.BinaryIO`

#### Parameters

`password` — Optional password for decryption.

#### Returns

The stream that represents the contents of the entry.

#### Raises

`RuntimeError` — The archive is in an incorrect state.

`RuntimeError` — Thrown if the archive has been disposed.

#### Remarks

Read from the stream to get the original content of a file. See examples section.

<a id="member-compression_progressed"></a><a id="member-compression_progressed-5d47e225cff8138f8470"></a>

### `compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`

#### Remarks

Event sender is an [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance.

<a id="member-extraction_progressed"></a><a id="member-extraction_progressed-72c4ec19e1f1a18e6e43"></a>

### `extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressCancelEventArgs) -> None`

#### Remarks

Event sender is an [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance. It is possible to cancel extraction.

### Remarks

Cast an [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance to [ArchiveEntryEncrypted](/zip/python-net/aspose.zip/archiveentryencrypted/) to determine whether the entry encrypted or not.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

