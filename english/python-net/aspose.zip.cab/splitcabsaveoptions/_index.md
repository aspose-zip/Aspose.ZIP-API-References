---
title: SplitCabSaveOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.cab/splitcabsaveoptions/
---

## SplitCabSaveOptions class

Options for saving a multi-volume CAB archive.

The SplitCabSaveOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`SplitCabSaveOptions(file_name: str, segment_size: int) -> None`](#member-__init__-a99be69754c101473bac)|Instantiates settings for saving a multi-volume CAB archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-close_entry_source"></a><a id="member-close_entry_source-88c258adcd3b011d469a"></a>`close_entry_source (read: bool; write: bool)`|Gets or sets a value indicating whether entries' sources should be closed right after an entry has been compressed.|
|<a id="member-file_name"></a><a id="member-file_name-d818d2831dfb282c4ae3"></a>`file_name (read: str)`|Gets the name of segments without extension.|
|<a id="member-segment_size"></a><a id="member-segment_size-23f6ac3f102a0d5cb8b7"></a>`segment_size (read: int)`|Gets the size of the segment.|
|<a id="member-skip_checksum_calculation"></a><a id="member-skip_checksum_calculation-ddbb687853978e496d58"></a>`skip_checksum_calculation (read: bool; write: bool)`|Gets or sets a value indicating whether to skip checksum calculation when saving the CAB archive.|

<a id="member-__init__"></a><a id="member-__init__-a99be69754c101473bac"></a>

### `SplitCabSaveOptions(file_name: str, segment_size: int) -> None`

#### Parameters

`file_name` — Name for volumes. May be with or without .cab extension.

`segment_size` — Size of a volume, from 65536 to 2147483647 bytes inclusive.

#### Raises

`ValueError` — `file_name` is null.

`ValueError` — `file_name` is empty, contains a path, non-ASCII characters, or characters not valid in a cabinet name.

`ValueError` — Segment size is outside the supported range.

#### Remarks

Names of files will be as follows: `file_name`1.cab, `file_name`2.cab, ..., `file_name``n`.cab.

 

All segments except the last one will normally have exactly `segment_size` bytes.

### See Also

* namespace [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* assembly [Aspose.Zip](/zip/python-net/)

