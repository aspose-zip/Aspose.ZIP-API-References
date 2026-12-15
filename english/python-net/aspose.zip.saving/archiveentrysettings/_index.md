---
title: ArchiveEntrySettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.saving/archiveentrysettings/
---

## ArchiveEntrySettings class

Settings used to compress or decompress entries.

The ArchiveEntrySettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`ArchiveEntrySettings(compression_settings: aspose.zip.saving.CompressionSettings \| None = None, encryption_settings: aspose.zip.saving.EncryptionSettings \| None = None) -> None`](#member-__init__-2845c5cc298d28a5bbf7)|Initializes a new instance of the [ArchiveEntrySettings](/zip/python-net/aspose.zip.saving/archiveentrysettings/) class.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-comment"></a><a id="member-comment-fb1cb6c896e59b6bb409"></a>`comment (read: str; write: str)`|Comment for the entry within ZIP archive.|
|[`compression_settings (read: aspose.zip.saving.CompressionSettings)`](#member-compression_settings-13779efed32ffb4d74de)|Gets settings for compression or decompression routine.|
|[`encryption_settings (read: aspose.zip.saving.EncryptionSettings)`](#member-encryption_settings-9521d797e305ebfe97c5)|Gets settings for encryption or decryption. Settings of particular entry may vary.|

<a id="member-__init__"></a><a id="member-__init__-2845c5cc298d28a5bbf7"></a>

### `ArchiveEntrySettings(compression_settings: aspose.zip.saving.CompressionSettings | None = None, encryption_settings: aspose.zip.saving.EncryptionSettings | None = None) -> None`

#### Parameters

`compression_settings` — Settings for compression. Pass null for default deflate settings. 

Can be one of these: 

- [DeflateCompressionSettings](/zip/python-net/aspose.zip.saving/deflatecompressionsettings/):
- [StoreCompressionSettings](/zip/python-net/aspose.zip.saving/storecompressionsettings/):
- [Bzip2CompressionSettings](/zip/python-net/aspose.zip.saving/bzip2compressionsettings/):
- [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/):
- [PPMdCompressionSettings](/zip/python-net/aspose.zip.saving/ppmdcompressionsettings/):
- [EnhancedDeflateCompressionSettings](/zip/python-net/aspose.zip.saving/enhanceddeflatecompressionsettings/):
- [XzCompressionSettings](/zip/python-net/aspose.zip.saving/xzcompressionsettings/):
- [ZstandardCompressionSettings](/zip/python-net/aspose.zip.saving/zstandardcompressionsettings/):

`encryption_settings` — Settings for encryption. Pass null if no need to encrypt or decrypt. 

Can be one of these: 

- [TraditionalEncryptionSettings](/zip/python-net/aspose.zip.saving/traditionalencryptionsettings/):
- [AesEcryptionSettings](/zip/python-net/aspose.zip.saving/aesecryptionsettings/):

<a id="member-compression_settings"></a><a id="member-compression_settings-13779efed32ffb4d74de"></a>

### `compression_settings (read: aspose.zip.saving.CompressionSettings)`

#### Remarks

Can be one of these: 

- [DeflateCompressionSettings](/zip/python-net/aspose.zip.saving/deflatecompressionsettings/):
- [StoreCompressionSettings](/zip/python-net/aspose.zip.saving/storecompressionsettings/):
- [Bzip2CompressionSettings](/zip/python-net/aspose.zip.saving/bzip2compressionsettings/):
- [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/):
- [PPMdCompressionSettings](/zip/python-net/aspose.zip.saving/ppmdcompressionsettings/):
- [EnhancedDeflateCompressionSettings](/zip/python-net/aspose.zip.saving/enhanceddeflatecompressionsettings/):
- [XzCompressionSettings](/zip/python-net/aspose.zip.saving/xzcompressionsettings/):
- [ZstandardCompressionSettings](/zip/python-net/aspose.zip.saving/zstandardcompressionsettings/):

<a id="member-encryption_settings"></a><a id="member-encryption_settings-9521d797e305ebfe97c5"></a>

### `encryption_settings (read: aspose.zip.saving.EncryptionSettings)`

#### Remarks

- [TraditionalEncryptionSettings](/zip/python-net/aspose.zip.saving/traditionalencryptionsettings/):
- [AesEcryptionSettings](/zip/python-net/aspose.zip.saving/aesecryptionsettings/):

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

