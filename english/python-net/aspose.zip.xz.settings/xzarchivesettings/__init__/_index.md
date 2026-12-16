---
title: XzArchiveSettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.xz.settings/xzarchivesettings/__init__/
---

<a id="member-__init__"></a>

## XzArchiveSettings() {#member-__init__-6ca5fda93ccaeeb8880d}

Initializes a new instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class using single LZMA2 compression.

```python
def __init__(self) -> None:
    ...
```

### Remarks

Default dictionary in LZMA2 filter size equals to 16 megabytes, default block size equals to 64 megabytes, a default checksum type is CRC32.

## XzArchiveSettings(filters, block\_size, check\_type) {#member-__init__-7d8bd8f3f1de66f65e56}

Initializes a new instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class with custom parameters.

```python
def __init__(self, filters: typing.Sequence[aspose.zip.xz.settings.XzFilterSettings], block_size: int, check_type: aspose.zip.xz.settings.XzCheckType, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`filters`|`typing.Sequence[`[`aspose.zip.xz.settings.XzFilterSettings`](/zip/python-net/aspose.zip.xz.settings/xzfiltersettings/)`]`|Filters (compressors) to be sequentially applied to create [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/). It can be either single [XzLZMA2FilterSettings](/zip/python-net/aspose.zip.xz.settings/xzlzma2filtersettings/) or pair of [XzBcjX86FilterSettings](/zip/python-net/aspose.zip.xz.settings/xzbcjx86filtersettings/) and [XzLZMA2FilterSettings](/zip/python-net/aspose.zip.xz.settings/xzlzma2filtersettings/)|
|`block_size`|`int`|Size xz archive block.|
|`check_type`|[`aspose.zip.xz.settings.XzCheckType`](/zip/python-net/aspose.zip.xz.settings/xzchecktype/)|Type of checksum calculation for uncompressed data.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`block_size` is negative.|
|`ValueError`|`filters` is `None`|
|`ValueError`|`filters` has less than one or more than two filters, or last filter is not [XzLZMA2FilterSettings](/zip/python-net/aspose.zip.xz.settings/xzlzma2filtersettings/).|

## See Also

* module [aspose.zip.xz.settings](/zip/python-net/aspose.zip.xz.settings/)
* class [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/)

