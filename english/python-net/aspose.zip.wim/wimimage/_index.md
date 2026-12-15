---
title: WimImage
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip.wim/wimimage/
---

## WimImage class

Represents a single image within wim archive.

The WimImage type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-all_entries"></a><a id="member-all_entries-4b75ede77143b333bbda"></a>`all_entries (read: typing.Iterable[aspose.zip.wim.WimEntry])`|Gets entries of [WimEntry](/zip/python-net/aspose.zip.wim/wimentry/) type constituting the image recursively.|
|<a id="member-parent"></a><a id="member-parent-20b804ac9711bd94632a"></a>`parent (read: aspose.zip.wim.WimArchive)`|Gets the archive the image belongs to.|
|<a id="member-root_directory"></a><a id="member-root_directory-5496dbb828f188662b4f"></a>`root_directory (read: aspose.zip.wim.WimDirectoryEntry)`|Gets the root directory entry of the image.|
### Methods
| Name | Description |
| :- | :- |
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files in the image to the directory provided.|
|[`get_entry(arg0: str) -> aspose.zip.wim.WimEntry`](#member-get_entry-17aa941c7fa103a95ec8)|Gets the entry of [WimEntry](/zip/python-net/aspose.zip.wim/wimentry/) type for a given path.|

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

`RuntimeError` — Thrown if the source stream has been disposed.

`FileNotFoundError` — The specified path is invalid (for example, it is on an unmapped drive).

#### Remarks

If the directory does not exist, it will be created.

<a id="member-get_entry"></a><a id="member-get_entry-17aa941c7fa103a95ec8"></a>

### `get_entry(arg0: str) -> aspose.zip.wim.WimEntry`

#### Parameters

`arg0` — The path of file or directory.

#### Returns

The entry of [WimEntry](/zip/python-net/aspose.zip.wim/wimentry/) type.

### See Also

* namespace [aspose.zip.wim](/zip/python-net/aspose.zip.wim/)
* assembly [Aspose.Zip](/zip/python-net/)

