---
title: WimFileEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip.wim/wimfileentry/
---

## WimFileEntry class

Represents a single file within wim archive.

**Inheritance:** [aspose.zip.wim.WimEntry](/zip/python-net/aspose.zip.wim/wimentry/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The WimFileEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-length"></a><a id="member-length-197818f9d3b6fe064688"></a>`length (read: int)`|Gets the length of the entry in bytes.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`open() -> typing.BinaryIO`](#member-open-4ef9083ee407a24c2366)|Opens the entry for extraction and provides a stream with entry content.|

## Inherited from [WimEntry](/zip/python-net/aspose.zip.wim/wimentry/)

### Properties
| Name | Description |
| :- | :- |
|[`alternate_data_streams (read: typing.Sequence[str])`](/zip/python-net/aspose.zip.wim/wimentry/#member-alternate_data_streams-20d7a689c095738fbea2)|Gets the names of the alternate data streams for a file or directory.|
|[`archive (read: aspose.zip.wim.WimArchive)`](/zip/python-net/aspose.zip.wim/wimentry/#member-archive-3611df069de0bb608f34)|Gets the archive the entry belongs to.|
|[`change_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.wim/wimentry/#member-change_time-bae1a99a432eceb5f24f)|Gets the last time the file or directory was changed.|
|[`creation_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.wim/wimentry/#member-creation_time-709dadf49921d2e20db0)|Gets the creation time of the file or directory.|
|[`file_attributes (read: int)`](/zip/python-net/aspose.zip.wim/wimentry/#member-file_attributes-ecb9fed3a9f7352c8776)|Gets the file or directory attributes.|
|[`full_path (read: str)`](/zip/python-net/aspose.zip.wim/wimentry/#member-full_path-acea460cc6934609a1ee)|Gets a full path of the entry within the image.|
|[`hard_link (read: int)`](/zip/python-net/aspose.zip.wim/wimentry/#member-hard_link-fb719d635f060ba42738)|Gets the hardlink id of the file or directory.|
|[`has_hard_links (read: bool)`](/zip/python-net/aspose.zip.wim/wimentry/#member-has_hard_links-37084c32aa464924cdd8)|Gets whether the file or directory is known by other names.|
|[`image (read: aspose.zip.wim.WimImage)`](/zip/python-net/aspose.zip.wim/wimentry/#member-image-993deca475cceba91e9a)|Gets the image the entry belongs to.|
|[`is_directory (read: bool)`](/zip/python-net/aspose.zip.wim/wimentry/#member-is_directory-926d2d7b03c65cc88e2c)|Gets a value indicating whether the entry represents a directory.|
|[`last_access_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.wim/wimentry/#member-last_access_time-cb13dbaffdfce97c291e)|Gets the last access time of the file or directory.|
|[`modification_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.wim/wimentry/#member-modification_time-0b625b00e398e56dcf70)|Gets the modification time of the file or directory.|
|[`name (read: str)`](/zip/python-net/aspose.zip.wim/wimentry/#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry within the image.|
|[`parent (read: aspose.zip.wim.WimDirectoryEntry)`](/zip/python-net/aspose.zip.wim/wimentry/#member-parent-3b8887b83d6a5903af96)|Gets the parent directory the entry belongs to.|
|[`short_name (read: str)`](/zip/python-net/aspose.zip.wim/wimentry/#member-short_name-4ebc89de6b6f4578ee42)|Gets short name of the entry within the image.|

<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>

### `extract(destination: typing.BinaryIO, /) -> None`

#### Parameters

`destination` — Destination stream. Must be writable.

#### Raises

`ValueError` — `destination` does not support writing.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Thrown if the source stream has been disposed.

<a id="member-extract-4408f462fcbd2927374e"></a>

### `extract(path: str | os.PathLike[str], /) -> pathlib.Path`

#### Parameters

`path` — The path to destination file. If the file already exists, it will be overwritten.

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

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

`RuntimeError` — Thrown if the source stream has been disposed.

<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>

### `open() -> typing.BinaryIO`

#### Returns

The stream that represents the contents of the entry.

#### Raises

`RuntimeError` — Thrown if the source stream has been disposed.

#### Remarks

Read from the stream to get the original content of a file. See examples section.

### See Also

* namespace [aspose.zip.wim](/zip/python-net/aspose.zip.wim/)
* assembly [Aspose.Zip](/zip/python-net/)

