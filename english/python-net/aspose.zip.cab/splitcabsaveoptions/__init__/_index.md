---
title: SplitCabSaveOptions constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.cab/splitcabsaveoptions/__init__/
---

<a id="member-__init__"></a>

## SplitCabSaveOptions(file\_name, segment\_size) {#member-__init__-a99be69754c101473bac}

Instantiates settings for saving a multi-volume CAB archive.

```python
def __init__(self, file_name: str, segment_size: int) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str`|Name for volumes. May be with or without .cab extension.|
|`segment_size`|`int`|Size of a volume, from 65536 to 2147483647 bytes inclusive.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`file_name` is `None`.|
|`ValueError`|`file_name` is empty, contains a path, non-ASCII characters, or characters not valid in a cabinet name.|
|`ValueError`|Segment size is outside the supported range.|

### Remarks

Names of files will be as follows: `file_name`1.cab, `file_name`2.cab, ..., `file_name``n`.cab.

 

All segments except the last one will normally have exactly `segment_size` bytes.

## See Also

* module [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* class [SplitCabSaveOptions](/zip/python-net/aspose.zip.cab/splitcabsaveoptions/)

