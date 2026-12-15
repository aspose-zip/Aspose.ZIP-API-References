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
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all the files in the image to the directory provided.|
|<a id="member-get_entry"></a><a id="member-get_entry-17aa941c7fa103a95ec8"></a>`get_entry(arg0: str) -> aspose.zip.wim.WimEntry`|Gets the entry of [WimEntry](/zip/python-net/aspose.zip.wim/wimentry/) type for a given path.|

### See Also

* namespace [aspose.zip.wim](/zip/python-net/aspose.zip.wim/)
* assembly [Aspose.Zip](/zip/python-net/)

