---
title: SplitSevenZipArchiveSaveOptions constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/splitsevenziparchivesaveoptions/__init__/
---

<a id="member-__init__"></a>

## SplitSevenZipArchiveSaveOptions(file\_name, segment\_size) {#member-__init__-f75cab874387f9d2ae3a}

Instantiates settings for saving a multi-volume 7z archive.

```python
def __init__(self, file_name: str, segment_size: int) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str`|Name for volumes. May be with or without .7z extension.|
|`segment_size`|`int`|Size of volume.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`segment_size` is less than 100.|

### Remarks

Some volumes may be less than `segment_size`. In most cases, the last segment will be less but rarely regular segments might be too.

 

Names of files will be as follows: `file_name`.7z.001, `file_name`.7z.002, ..., `file_name`.7z.(n).

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [SplitSevenZipArchiveSaveOptions](/zip/python-net/aspose.zip.saving/splitsevenziparchivesaveoptions/)

