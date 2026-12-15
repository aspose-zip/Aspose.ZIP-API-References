---
title: SplitArchiveSaveOptions constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/splitarchivesaveoptions/__init__/
---

<a id="member-__init__"></a>

## SplitArchiveSaveOptions(file\_name, segment\_size) {#member-__init__-e6c4e5bdf80f72e37779}

Instantiates settings for saving a multi-volume ZIP archive.

```python
def __init__(self, file_name: str, segment_size: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str`|Name for volumes. May be with or without .zip extension.|
|`segment_size`|`int`|Size of a volume.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Segment size is less than 65536 bytes.|

### Remarks

Some volumes may be less than `segment_size`. In most cases, the last segment will be less but rarely regular segments might be too.

 

Names of files will be as follows: `file_name`.z01, `file_name`.z02, ..., `file_name`.z(n-1), `file_name`.zip.

## SplitArchiveSaveOptions(segment\_size) {#member-__init__-57417b24a0645b316c80}

Instantiates settings for saving a multi-volume ZIP archive.

```python
def __init__(self, segment_size: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`segment_size`|`int`|Size of a volume.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Segment size is less than 65536 bytes.|

### Remarks

Use this `SplitArchiveSaveOptions` instance without file name with [aspose.zip.Archive.save\_split](/zip/python-net/aspose.zip/archive/save_split/#member-save_split-f4abcf134a4cdda3152a) method.

 

Some volumes may be less than `segment_size`. In most cases, the last segment will be less but rarely regular segments might be too.

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [SplitArchiveSaveOptions](/zip/python-net/aspose.zip.saving/splitarchivesaveoptions/)

