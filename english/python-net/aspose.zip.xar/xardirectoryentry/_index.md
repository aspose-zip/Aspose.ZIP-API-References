---
title: XarDirectoryEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.zip.xar/xardirectoryentry/
---

## XarDirectoryEntry class

Represents directory entry within xar archive.

**Inheritance:** [aspose.zip.xar.XarEntry](/zip/python-net/aspose.zip.xar/xarentry/)

The XarDirectoryEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-all_entries"></a><a id="member-all_entries-7cfb80b519e3ef12d472"></a>`all_entries (read: typing.Iterable[aspose.zip.xar.XarEntry])`|Gets all entries of [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/) type constituting the directory recursively.|
|<a id="member-directories"></a><a id="member-directories-a74382c9d4698986eb74"></a>`directories (read: typing.Iterable[aspose.zip.xar.XarDirectoryEntry])`|Gets entries of [XarDirectoryEntry](/zip/python-net/aspose.zip.xar/xardirectoryentry/) type constituting the directory.|
|<a id="member-files"></a><a id="member-files-22cc6da47ddc1d26f794"></a>`files (read: typing.Iterable[aspose.zip.xar.XarFileEntry])`|Gets entries of [XarFileEntry](/zip/python-net/aspose.zip.xar/xarfileentry/) type constituting the directory.|
|<a id="member-files_and_directories"></a><a id="member-files_and_directories-b8ef64209d3ef53bfe41"></a>`files_and_directories (read: typing.Iterable[aspose.zip.xar.XarEntry])`|Gets entries of [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/) type constituting the directory.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all the files in the current directory to the directory provided.|

## Inherited from [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/)

### Properties
| Name | Description |
| :- | :- |
|[`creation_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.xar/xarentry/#member-creation_time-709dadf49921d2e20db0)|Gets the creation time of the file or directory.|
|[`full_path (read: str)`](/zip/python-net/aspose.zip.xar/xarentry/#member-full_path-acea460cc6934609a1ee)|Gets a full path of the entry within the archive.|
|[`is_directory (read: bool)`](/zip/python-net/aspose.zip.xar/xarentry/#member-is_directory-926d2d7b03c65cc88e2c)|Gets a value indicating whether the entry represents a directory.|
|[`last_access_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.xar/xarentry/#member-last_access_time-cb13dbaffdfce97c291e)|Gets the last access time of the file or directory.|
|[`modification_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.xar/xarentry/#member-modification_time-0b625b00e398e56dcf70)|Gets the modification time of the file or directory.|
|[`name (read: str)`](/zip/python-net/aspose.zip.xar/xarentry/#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry within the archive.|
|[`parent (read: aspose.zip.xar.XarDirectoryEntry)`](/zip/python-net/aspose.zip.xar/xarentry/#member-parent-e02af28d6f2785a807ad)|Gets the parent directory the entry belongs to.|
### Methods
| Name | Description |
| :- | :- |
|[`__repr__() -> str`](/zip/python-net/aspose.zip.xar/xarentry/#member-__repr__-614fd5bd7cb9c982df40)|Returns a string representation of the object.|

### See Also

* namespace [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* assembly [Aspose.Zip](/zip/python-net/)

