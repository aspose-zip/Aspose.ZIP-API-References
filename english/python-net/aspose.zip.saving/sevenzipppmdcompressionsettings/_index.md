---
title: SevenZipPPMdCompressionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 230
url: /python-net/aspose.zip.saving/sevenzipppmdcompressionsettings/
---

## SevenZipPPMdCompressionSettings class

Settings for PPMd compression method within 7z archive.

**Inheritance:** [aspose.zip.saving.SevenZipCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipcompressionsettings/)

The SevenZipPPMdCompressionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`SevenZipPPMdCompressionSettings() -> None`](#member-__init__-44be2768c96a0f8bcffc)|Instantiates settings for PPMd compression method within 7z archive with default model order and sub-allocator size.|
|[`SevenZipPPMdCompressionSettings(max_order: int, suballocator_size: int, /) -> None`](#member-__init__-ad1279eba9eee377f05a)|Instantiates settings for PPMd compression method within 7z archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-max_order"></a><a id="member-max_order-86361f69ea12496ae7c8"></a>`max_order (read: int)`|Gets the maximum order.|
|<a id="member-method"></a><a id="member-method-ccb827bea0a801094a7b"></a>`method (read: aspose.zip.saving.SevenZipCompressionMethod)`|Gets compression or decompression method.|
|<a id="member-suballocator_size"></a><a id="member-suballocator_size-a26869509cda289633c0"></a>`suballocator_size (read: int)`|Gets the sub-allocator size in MB.|

<a id="member-__init__"></a><a id="member-__init__-44be2768c96a0f8bcffc"></a>

### `SevenZipPPMdCompressionSettings() -> None`

#### Remarks

The default model order is 6 and sub-allocator size is 16MB.

<a id="member-__init__-ad1279eba9eee377f05a"></a>

### `SevenZipPPMdCompressionSettings(max_order: int, suballocator_size: int, /) -> None`

#### Parameters

`max_order` — Maximum order.

`suballocator_size` — Memory size in MB suballocator may consume.

#### Raises

`ValueError` — `max_order` is not between 2 and 32, or `suballocator_size` is not between 1 and 1024.

#### Remarks

Bigger model orders almost surely results in better compression and surely more memory and CPU usage.

 

The PPMd algorithm might need a lot of memory, especially when used on large files and/or used with large model order. If ppmd needs more memory than you give it, the compression will be worse.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

