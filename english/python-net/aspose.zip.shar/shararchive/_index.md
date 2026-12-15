---
title: SharArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.shar/shararchive/
---

## SharArchive class

This class represents a shar archive file.

The SharArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-341014af55c46d913dc7"></a>`SharArchive() -> None`|Initializes a new instance of the [SharArchive](/zip/python-net/aspose.zip.shar/shararchive/) class.|
|[`SharArchive(path: str \| os.PathLike[str], /) -> None`](#member-__init__-ec4edd0bc3cacf29a542)|Initializes a new instance of the [SharArchive](/zip/python-net/aspose.zip.shar/shararchive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-c9b9a377eac690e88d59"></a>`entries (read: typing.Sequence[aspose.zip.shar.SharEntry])`|Gets entries of [SharEntry](/zip/python-net/aspose.zip.shar/sharentry/) type constituting the archive.|
### Methods
| Name | Description |
| :- | :- |
|[`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.shar.SharArchive`](#member-create_entries-5610b5b12e2bbf62e48a)|Adds to the archive all the files and directories recursively in the directory given.|
|[`create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.shar.SharEntry`](#member-create_entry-82956a5b7b6d6fbbc0bf)|Create a single entry within the archive.|
|[`create_entry(name: str, source_path: str \| os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.shar.SharEntry`](#member-create_entry-3d317038caac5fbbb979)|Create a single entry within the archive.|
|[`delete_entry(entry: aspose.zip.shar.SharEntry, /) -> aspose.zip.shar.SharArchive`](#member-delete_entry-6f0f4bd80363ada77959)|Removes the first occurrence of a specific entry from the entry list.|
|[`delete_entry(entry_index: int, /) -> aspose.zip.shar.SharArchive`](#member-delete_entry-b9959f3d901e396831fc)|Removes the entry from the entry list by index.|
|[`save(output: typing.BinaryIO, /) -> None`](#member-save-63cc3953d29401b0f760)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], /) -> None`](#member-save-7a87642dedb88999c864)|Saves archive to a destination file provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-d6b921caa6e12e221b5b"></a>`__enter__() -> aspose.zip.shar.SharArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-ec4edd0bc3cacf29a542"></a>

### `SharArchive(path: str | os.PathLike[str], /) -> None`

#### Parameters

`path` — Path to the source of the archive.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

<a id="member-create_entries"></a><a id="member-create_entries-5610b5b12e2bbf62e48a"></a>

### `create_entries(source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.shar.SharArchive`

#### Parameters

`source_directory` — Directory to compress.

`include_root_directory` — Indicates whether to include the root directory itself or not.

#### Returns

Shar entry instance.

#### Raises

`ValueError` — `source_directory` is null.

`ValueError` — `source_directory` contains invalid characters such as ", &lt;, &gt;, or |.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. The specified path, file name, or both are too long.

`OSError` — `source_directory` stands for a file, not for a directory.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-create_entry"></a><a id="member-create_entry-82956a5b7b6d6fbbc0bf"></a>

### `create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.shar.SharEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

#### Returns

Shar entry instance.

#### Raises

`ValueError` — `name` is null.`source` is null.

`ValueError` — `name` is empty.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — This archive is opened for extraction.

<a id="member-create_entry-3d317038caac5fbbb979"></a>

### `create_entry(name: str, source_path: str | os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.shar.SharEntry`

#### Parameters

`name` — The name of the entry.

`source_path` — Path to file to be compressed.

`open_immediately` — True, if open the file immediately, otherwise open the file on archive saving.

#### Returns

Shar entry instance.

#### Raises

`ValueError` — `source_path` is null.

`ValueError` — The `source_path` is empty, contains only white spaces, or contains invalid characters. - or - File name, as a part of `name`, exceeds 100 symbols.

`PermissionError` — Access to file `source_path` is denied.

`OSError` — The specified `source_path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters. - or - `name` is too long for shar.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `source_path` contains a colon (:) in the middle of the string.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — This archive is opened for extraction.

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `source_path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is disposed.

<a id="member-delete_entry"></a><a id="member-delete_entry-6f0f4bd80363ada77959"></a>

### `delete_entry(entry: aspose.zip.shar.SharEntry, /) -> aspose.zip.shar.SharArchive`

#### Parameters

`entry` — The entry to remove from the entries list.

#### Returns

Shar entry instance.

#### Raises

`ValueError` — `entry` is null.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — This archive is opened for extraction.

<a id="member-delete_entry-b9959f3d901e396831fc"></a>

### `delete_entry(entry_index: int, /) -> aspose.zip.shar.SharArchive`

#### Parameters

`entry_index` — The zero-based index of the entry to remove.

#### Returns

The archive with the entry deleted.

#### Raises

`ValueError` — `entry_index` is less than 0.-or- `entry_index` is equal to or greater than `Entries` count.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — This archive is opened for extraction.

<a id="member-save"></a><a id="member-save-63cc3953d29401b0f760"></a>

### `save(output: typing.BinaryIO, /) -> None`

#### Parameters

`output` — Destination stream.

#### Raises

`ValueError` — `output` is null.

`ValueError` — `output` is not writable. - or - `output` is the same stream we extract from.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — This archive is opened for extraction.

#### Remarks

`output` must be writable.

<a id="member-save-7a87642dedb88999c864"></a>

### `save(destination_file_name: str | os.PathLike[str], /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

#### Raises

`ValueError` — `destination_file_name` is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.

`ValueError` — `destination_file_name` is null.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`FileNotFoundError` — The specified `destination_file_name` is invalid, (for example, it is on an unmapped drive).

`OSError` — An I/O error occurred while opening the file.

`PermissionError` — `destination_file_name` specified a file that is read-only and access is not Read.-or- path specified a directory.-or- The caller does not have the required permission.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `destination_file_name` is in an invalid format.

`FileNotFoundError` — The file is not found.

`RuntimeError` — Archive has been disposed and cannot be used.

`RuntimeError` — This archive is opened for extraction.

#### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

### See Also

* namespace [aspose.zip.shar](/zip/python-net/aspose.zip.shar/)
* assembly [Aspose.Zip](/zip/python-net/)

