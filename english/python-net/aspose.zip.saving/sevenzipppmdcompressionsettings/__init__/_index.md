---
title: SevenZipPPMdCompressionSettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/sevenzipppmdcompressionsettings/__init__/
---

<a id="member-__init__"></a>

## SevenZipPPMdCompressionSettings() {#member-__init__-44be2768c96a0f8bcffc}

Instantiates settings for PPMd compression method within 7z archive with default model order and sub-allocator size.

```python
def __init__(self) -> None:
    ...
```

### Remarks

The default model order is 6 and sub-allocator size is 16MB.

## SevenZipPPMdCompressionSettings(max\_order, suballocator\_size) {#member-__init__-ad1279eba9eee377f05a}

Instantiates settings for PPMd compression method within 7z archive.

```python
def __init__(self, max_order: int, suballocator_size: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`max_order`|`int`|Maximum order.|
|`suballocator_size`|`int`|Memory size in MB suballocator may consume.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`max_order` is not between 2 and 32, or `suballocator_size` is not between 1 and 1024.|

### Remarks

Bigger model orders almost surely results in better compression and surely more memory and CPU usage.

 

The PPMd algorithm might need a lot of memory, especially when used on large files and/or used with large model order. If ppmd needs more memory than you give it, the compression will be worse.

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [SevenZipPPMdCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipppmdcompressionsettings/)

