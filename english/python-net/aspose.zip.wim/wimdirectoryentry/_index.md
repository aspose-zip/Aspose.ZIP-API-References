---
title: WimDirectoryEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.wim/wimdirectoryentry/
---

## WimDirectoryEntry class

Represents a single directory within wim archive.

**Inheritance:** [aspose.zip.wim.WimEntry](/zip/python-net/aspose.zip.wim/wimentry/)

The WimDirectoryEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-all_entries"></a><a id="member-all_entries-4b75ede77143b333bbda"></a>`all_entries (read: typing.Iterable[aspose.zip.wim.WimEntry])`|Gets all entries of [WimEntry](/zip/python-net/aspose.zip.wim/wimentry/) type constituting the directory recursively.|
|<a id="member-directories"></a><a id="member-directories-982f5324fb9e4f68e447"></a>`directories (read: typing.Sequence[aspose.zip.wim.WimDirectoryEntry])`|Gets entries of [WimDirectoryEntry](/zip/python-net/aspose.zip.wim/wimdirectoryentry/) type constituting the directory.|
|<a id="member-files"></a><a id="member-files-059891709108a633a7d6"></a>`files (read: typing.Sequence[aspose.zip.wim.WimFileEntry])`|Gets entries of [WimFileEntry](/zip/python-net/aspose.zip.wim/wimfileentry/) type constituting the directory.|
|<a id="member-files_and_directories"></a><a id="member-files_and_directories-e5bdd5f6ff44f52574fd"></a>`files_and_directories (read: typing.Iterable[aspose.zip.wim.WimEntry])`|Gets entries of [WimEntry](/zip/python-net/aspose.zip.wim/wimentry/) type constituting the directory.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files in the current directory to the directory provided.|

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

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — path is null

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — path is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`RuntimeError` — Thrown if the source has been disposed.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

#### Remarks

If the directory does not exist, it will be created.

### See Also

* namespace [aspose.zip.wim](/zip/python-net/aspose.zip.wim/)
* assembly [Aspose.Zip](/zip/python-net/)

