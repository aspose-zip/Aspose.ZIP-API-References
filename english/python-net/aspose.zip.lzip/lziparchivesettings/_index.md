---
title: LzipArchiveSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.lzip/lziparchivesettings/
---

## LzipArchiveSettings class

The class contains setting of a particular lzip archive.

The LzipArchiveSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`LzipArchiveSettings(dictionary_size: int, max_member_size: int = 62914560) -> None`](#member-__init__-7e414e395b30adf7a654)|Initializes a new instance of the [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/) with particular dictionary size.|
### Properties
| Name | Description |
| :- | :- |
|[`compression_threads (read: int; write: int)`](#member-compression_threads-b97448cdc75e8ca6c369)|Gets or sets compression thread count. If the value is greater than 1, multithreading compression will be used.|
|<a id="member-dictionary_size"></a><a id="member-dictionary_size-735a8e618821ed0fc92f"></a>`dictionary_size (read: int)`|Gets the size of dictionary which used by LZMA compression.|
|<a id="member-fast_speed"></a><a id="member-fast_speed-073c470de832e42035f6"></a>`static fast_speed (read: aspose.zip.lzip.LzipArchiveSettings)`|Gets the instance of the [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/) class with dictionary size equals to 1 megabyte in LZMA filter.|
|<a id="member-fastest_speed"></a><a id="member-fastest_speed-580bd0c7938b8b75b9e8"></a>`static fastest_speed (read: aspose.zip.lzip.LzipArchiveSettings)`|Gets the instance of the [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/) class with dictionary size equals to 65536 bytes in LZMA filter.|
|<a id="member-high_compression"></a><a id="member-high_compression-4c38768bd17fd6fbe26d"></a>`static high_compression (read: aspose.zip.lzip.LzipArchiveSettings)`|Gets the instance of the [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/) class with dictionary size equals to 32 megabytes in LZMA filter.|
|<a id="member-max_member_size"></a><a id="member-max_member_size-87df7086886157e7b79d"></a>`max_member_size (read: int)`|Gets the maximum size of one member in lzip archive presented in bytes.|
|<a id="member-maximum_compression"></a><a id="member-maximum_compression-e815f51e281c8f2b2a6f"></a>`static maximum_compression (read: aspose.zip.lzip.LzipArchiveSettings)`|Gets the instance of the [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/) class with dictionary size equals to 64 megabytes in LZMA filter.|
|<a id="member-normal"></a><a id="member-normal-5682eb29a62b4583a70f"></a>`static normal (read: aspose.zip.lzip.LzipArchiveSettings)`|Gets the instance of the [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/) class with dictionary size equals to 16 megabytes in LZMA filter.|

<a id="member-__init__"></a><a id="member-__init__-7e414e395b30adf7a654"></a>

### `LzipArchiveSettings(dictionary_size: int, max_member_size: int = 62914560) -> None`

#### Parameters

`dictionary_size` — Dictionary size for LZMA compression in bytes.

`max_member_size` — Maximum size of one member in lzip archive presented in bytes. The default value is 60 MB.

#### Raises

`ValueError` — Thrown when dictionarySize is outside the allowable range of values.

<a id="member-compression_threads"></a><a id="member-compression_threads-b97448cdc75e8ca6c369"></a>

### `compression_threads (read: int; write: int)`

#### Raises

`ValueError` — The number of threads is more than 100.

#### Remarks

Do not set this number more than CPU cores.

### See Also

* namespace [aspose.zip.lzip](/zip/python-net/aspose.zip.lzip/)
* assembly [Aspose.Zip](/zip/python-net/)

