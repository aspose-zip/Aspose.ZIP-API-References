---
title: SplitArchiveSaveOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 250
url: /python-net/aspose.zip.saving/splitarchivesaveoptions/
---

## SplitArchiveSaveOptions class

Options for saving a multi-volume ZIP archive.

The SplitArchiveSaveOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`SplitArchiveSaveOptions(file_name: str, segment_size: int, /) -> None`](#member-__init__-e6c4e5bdf80f72e37779)|Instantiates settings for saving a multi-volume ZIP archive.|
|[`SplitArchiveSaveOptions(segment_size: int, /) -> None`](#member-__init__-57417b24a0645b316c80)|Instantiates settings for saving a multi-volume ZIP archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-archive_comment"></a><a id="member-archive_comment-047502f2061e8ec66525"></a>`archive_comment (read: str; write: str)`|Gets or sets optional comment for the Zip file.|
|<a id="member-close_entry_source"></a><a id="member-close_entry_source-88c258adcd3b011d469a"></a>`close_entry_source (read: bool; write: bool)`|Gets or sets a value indicating whether entries' sources should be closed right after an entry has been compressed.|
|[`encoding (read: str; write: str)`](#member-encoding-b8d58ae58bcbe028fded)|Gets or sets encoding for converting file names and other strings to bytes.|
|<a id="member-events_bag"></a><a id="member-events_bag-06dcc92984765c275bd2"></a>`events_bag (read: aspose.zip.saving.EventsBag; write: aspose.zip.saving.EventsBag)`|Gets or sets container of events raising on archive saving.|
|<a id="member-file_name"></a><a id="member-file_name-d818d2831dfb282c4ae3"></a>`file_name (read: str)`|Gets the name of segments without extension.|
|<a id="member-segment_size"></a><a id="member-segment_size-23f6ac3f102a0d5cb8b7"></a>`segment_size (read: int)`|Gets the size of the segment.|

<a id="member-__init__"></a><a id="member-__init__-e6c4e5bdf80f72e37779"></a>

### `SplitArchiveSaveOptions(file_name: str, segment_size: int, /) -> None`

#### Parameters

`file_name` — Name for volumes. May be with or without .zip extension.

`segment_size` — Size of a volume.

#### Raises

`ValueError` — Segment size is less than 65536 bytes.

#### Remarks

Some volumes may be less than `segment_size`. In most cases, the last segment will be less but rarely regular segments might be too.

 

Names of files will be as follows: `file_name`.z01, `file_name`.z02, ..., `file_name`.z(n-1), `file_name`.zip.

<a id="member-__init__-57417b24a0645b316c80"></a>

### `SplitArchiveSaveOptions(segment_size: int, /) -> None`

#### Parameters

`segment_size` — Size of a volume.

#### Raises

`ValueError` — Segment size is less than 65536 bytes.

#### Remarks

Use this `SplitArchiveSaveOptions` instance without file name with [aspose.zip.Archive.save\_split](/zip/python-net/aspose.zip/archive/#member-save_split-f4abcf134a4cdda3152a) method.

 

Some volumes may be less than `segment_size`. In most cases, the last segment will be less but rarely regular segments might be too.

<a id="member-encoding"></a><a id="member-encoding-b8d58ae58bcbe028fded"></a>

### `encoding (read: str; write: str)`

#### Remarks

If not set, code page 437 will be used.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

