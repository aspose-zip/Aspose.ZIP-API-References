---
title: SplitSevenZipArchiveSaveOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 260
url: /python-net/aspose.zip.saving/splitsevenziparchivesaveoptions/
---

## SplitSevenZipArchiveSaveOptions class

Options for saving a multi-volume 7-zip archive.

The SplitSevenZipArchiveSaveOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`SplitSevenZipArchiveSaveOptions(file_name: str, segment_size: int) -> None`](#member-__init__-f75cab874387f9d2ae3a)|Instantiates settings for saving a multi-volume 7z archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-file_name"></a><a id="member-file_name-d818d2831dfb282c4ae3"></a>`file_name (read: str)`|Gets the name of segments without extension.|
|<a id="member-segment_size"></a><a id="member-segment_size-23f6ac3f102a0d5cb8b7"></a>`segment_size (read: int)`|Gets the size of the segment.|

<a id="member-__init__"></a><a id="member-__init__-f75cab874387f9d2ae3a"></a>

### `SplitSevenZipArchiveSaveOptions(file_name: str, segment_size: int) -> None`

#### Parameters

`file_name` — Name for volumes. May be with or without .7z extension.

`segment_size` — Size of volume.

#### Raises

`ValueError` — `segment_size` is less than 100.

#### Remarks

Some volumes may be less than `segment_size`. In most cases, the last segment will be less but rarely regular segments might be too.

 

Names of files will be as follows: `file_name`.7z.001, `file_name`.7z.002, ..., `file_name`.7z.(n).

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

