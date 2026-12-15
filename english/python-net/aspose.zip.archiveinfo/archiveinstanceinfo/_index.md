---
title: ArchiveInstanceInfo
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.archiveinfo/archiveinstanceinfo/
---

## ArchiveInstanceInfo class

Represents information about the archive instance.

The ArchiveInstanceInfo type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-are_file_names_encrypted"></a><a id="member-are_file_names_encrypted-54fbf9d22f08a540e1ee"></a>`are_file_names_encrypted (read: bool)`|Gets a value indicating whether the names of entries (files) of the archive are encrypted.|
|<a id="member-format_info"></a><a id="member-format_info-af655bc81ec292f4f118"></a>`format_info (read: aspose.zip.archiveinfo.ArchiveFormatInfo)`|Gets the archive format info.|
|<a id="member-is_content_encrypted"></a><a id="member-is_content_encrypted-35e9e85b932d347581c2"></a>`is_content_encrypted (read: bool)`|Gets a value indicating whether the content of the archive is encrypted.|
### Methods
| Name | Description |
| :- | :- |
|[`static get_archive_format_info(stream: typing.BinaryIO, /) -> aspose.zip.archiveinfo.ArchiveFormatInfo`](#member-get_archive_format_info-998289a0a4e7bbfdcdc3)|Gets archive format info.|
|[`static get_archive_format_info(file_name: str \| os.PathLike[str], /) -> aspose.zip.archiveinfo.ArchiveFormatInfo`](#member-get_archive_format_info-81f8ce5545e9bc0f22fe)|Gets archive format info.|
|[`static get_archive_instance_info(stream: typing.BinaryIO, /) -> aspose.zip.archiveinfo.ArchiveInstanceInfo`](#member-get_archive_instance_info-3b7e71334ed94cc59305)|Gets archive instance info.|
|[`static get_archive_instance_info(file_name: str \| os.PathLike[str], /) -> aspose.zip.archiveinfo.ArchiveInstanceInfo`](#member-get_archive_instance_info-821073b418aa331775a9)|Gets archive instance info.|

<a id="member-get_archive_format_info"></a><a id="member-get_archive_format_info-998289a0a4e7bbfdcdc3"></a>

### `static get_archive_format_info(stream: typing.BinaryIO, /) -> aspose.zip.archiveinfo.ArchiveFormatInfo`

#### Parameters

`stream` — The stream of the archive file.

#### Returns

Information about archive format.

#### Raises

`ValueError` — `stream` is null.

`ValueError` — `stream` is not seekable.

<a id="member-get_archive_format_info-81f8ce5545e9bc0f22fe"></a>

### `static get_archive_format_info(file_name: str | os.PathLike[str], /) -> aspose.zip.archiveinfo.ArchiveFormatInfo`

#### Parameters

`file_name` — The filename of the archive file.

#### Returns

Information about archive format.

#### Raises

`ValueError` — `file_name` is null.

`ValueError` — The `file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `file_name` is denied.

`OSError` — The specified `file_name` exceeds the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `file_name` contains a colon (:) in the middle of the string.

`OSError` — An I/O error occurred while opening the file.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`FileNotFoundError` — The file specified was not found.

<a id="member-get_archive_instance_info"></a><a id="member-get_archive_instance_info-3b7e71334ed94cc59305"></a>

### `static get_archive_instance_info(stream: typing.BinaryIO, /) -> aspose.zip.archiveinfo.ArchiveInstanceInfo`

#### Parameters

`stream` — The stream of the archive file.

#### Returns

Information about archive instance or null if format was not detected.

#### Raises

`ValueError` — `stream` is null.

`ValueError` — `stream` is not seekable.

<a id="member-get_archive_instance_info-821073b418aa331775a9"></a>

### `static get_archive_instance_info(file_name: str | os.PathLike[str], /) -> aspose.zip.archiveinfo.ArchiveInstanceInfo`

#### Parameters

`file_name` — The filename of the archive file.

#### Returns

Information about archive instance or null if format was not detected.

#### Raises

`ValueError` — `file_name` is null.

`ValueError` — The `file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `file_name` is denied.

`OSError` — The specified `file_name` exceeds the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `file_name` contains a colon (:) in the middle of the string.

`OSError` — An I/O error occurred while opening the file.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`FileNotFoundError` — The file specified was not found.

### See Also

* namespace [aspose.zip.archiveinfo](/zip/python-net/aspose.zip.archiveinfo/)
* assembly [Aspose.Zip](/zip/python-net/)

