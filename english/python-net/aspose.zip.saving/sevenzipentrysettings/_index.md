---
title: SevenZipEntrySettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 200
url: /python-net/aspose.zip.saving/sevenzipentrysettings/
---

## SevenZipEntrySettings class

Settings used to compress or decompress 7Z entries.

The SevenZipEntrySettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`SevenZipEntrySettings(compression_settings: aspose.zip.saving.SevenZipCompressionSettings \| None = None, encryption_settings: aspose.zip.saving.SevenZipEncryptionSettings \| None = None) -> None`](#member-__init__-8837f4df8db48c25beeb)|Initializes a new instance of the [SevenZipEntrySettings](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/) class.|
### Properties
| Name | Description |
| :- | :- |
|[`compress_header (read: bool; write: bool)`](#member-compress_header-4d509eb369c852cada20)|Gets or sets value indicating whether to compress archive header.|
|<a id="member-compression_settings"></a><a id="member-compression_settings-8f9afd84704bfd6aa914"></a>`compression_settings (read: aspose.zip.saving.SevenZipCompressionSettings)`|Gets settings for compression or decompression routine.|
|[`encryption_settings (read: aspose.zip.saving.SevenZipEncryptionSettings)`](#member-encryption_settings-7d9a744782dac1ebf2bb)|Gets settings for encryption or decryption. Settings of particular entry may vary.|
|[`solid (read: bool; write: bool)`](#member-solid-7696b88b7beee830e149)|Gets or sets value indicating whether to concatenate entries and treat them as a single data block.|

<a id="member-__init__"></a><a id="member-__init__-8837f4df8db48c25beeb"></a>

### `SevenZipEntrySettings(compression_settings: aspose.zip.saving.SevenZipCompressionSettings | None = None, encryption_settings: aspose.zip.saving.SevenZipEncryptionSettings | None = None) -> None`

#### Parameters

`compression_settings` — Settings for compression. Pass null for default LZMA settings. 

Can be one of these: 

- [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/):
- [SevenZipLZMA2CompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzma2compressionsettings/):
- [SevenZipBZip2CompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipbzip2compressionsettings/):
- [SevenZipStoreCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipstorecompressionsettings/):
- [SevenZipPPMdCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipppmdcompressionsettings/):

`encryption_settings` — Settings for encryption. Pass null if no need to encrypt or decrypt. 

Can be only one: 

- [SevenZipAESEncryptionSettings](/zip/python-net/aspose.zip.saving/sevenzipaesencryptionsettings/):

<a id="member-compress_header"></a><a id="member-compress_header-4d509eb369c852cada20"></a>

### `compress_header (read: bool; write: bool)`

#### Remarks

This setting is equivalent `-mhc=on` switch of 7-Zip tool. Currently, it is incompatible with header encryption.

<a id="member-encryption_settings"></a><a id="member-encryption_settings-7d9a744782dac1ebf2bb"></a>

### `encryption_settings (read: aspose.zip.saving.SevenZipEncryptionSettings)`

#### Remarks

The [SevenZipAESEncryptionSettings](/zip/python-net/aspose.zip.saving/sevenzipaesencryptionsettings/) is only option for 7Z archives.

<a id="member-solid"></a><a id="member-solid-7696b88b7beee830e149"></a>

### `solid (read: bool; write: bool)`

#### Remarks

Provide `SevenZipEntrySettings` for solid 7z archive on archive instantiation.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

