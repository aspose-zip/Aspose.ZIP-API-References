---
title: XzArchiveSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.xz.settings/xzarchivesettings/
---

## XzArchiveSettings class

The class contains a set of setting particular xz archive.

The XzArchiveSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-6ca5fda93ccaeeb8880d"></a>`XzArchiveSettings() -> None`|Initializes a new instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class using single LZMA2 compression.|
|<a id="member-__init__-7d8bd8f3f1de66f65e56"></a>`XzArchiveSettings(filters: typing.Sequence[aspose.zip.xz.settings.XzFilterSettings], block_size: int, check_type: aspose.zip.xz.settings.XzCheckType, /) -> None`|Initializes a new instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class with custom parameters.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-compression_threads"></a><a id="member-compression_threads-b97448cdc75e8ca6c369"></a>`compression_threads (read: int; write: int)`|Gets or sets compression thread count. If the value is greater than 1, multithreading compression will be used.|
|<a id="member-fast_speed"></a><a id="member-fast_speed-d01b83f84e83d75e3e93"></a>`static fast_speed (read: aspose.zip.xz.settings.XzArchiveSettings)`|Gets the instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class with dictionary size equals to 1 megabyte in LZMA2 filter, block size equals to 4 megabytes and CRC32 checksum.|
|<a id="member-fastest_speed"></a><a id="member-fastest_speed-5c98a60258e40567d701"></a>`static fastest_speed (read: aspose.zip.xz.settings.XzArchiveSettings)`|Gets the instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class with dictionary size equals to 65536 bytes in LZMA2 filter, block size equals to 1 megabyte and CRC32 checksum.|
|<a id="member-high_compression"></a><a id="member-high_compression-2b4efbb10177fea06ef3"></a>`static high_compression (read: aspose.zip.xz.settings.XzArchiveSettings)`|Gets the instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class with dictionary size equals to 32 megabytes in LZMA2 filter, block size equals to 128 megabytes and CRC32 checksum.|
|<a id="member-maximum_compression"></a><a id="member-maximum_compression-859d5149eb31b28fd042"></a>`static maximum_compression (read: aspose.zip.xz.settings.XzArchiveSettings)`|Gets the instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class with dictionary size equals to 64 megabytes in LZMA2 filter, block size equals to 256 megabytes and CRC32 checksum.|
|<a id="member-normal"></a><a id="member-normal-653102a83f0891294ad8"></a>`static normal (read: aspose.zip.xz.settings.XzArchiveSettings)`|Gets the instance of the [XzArchiveSettings](/zip/python-net/aspose.zip.xz.settings/xzarchivesettings/) class with dictionary size equals to 16 megabytes in LZMA2 filter, block size equals to 64 megabytes and CRC32 checksum.|

### See Also

* namespace [aspose.zip.xz.settings](/zip/python-net/aspose.zip.xz.settings/)
* assembly [Aspose.Zip](/zip/python-net/)

