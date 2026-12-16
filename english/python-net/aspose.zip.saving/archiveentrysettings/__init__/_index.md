---
title: ArchiveEntrySettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/archiveentrysettings/__init__/
---

<a id="member-__init__"></a>

## ArchiveEntrySettings(compression\_settings, encryption\_settings) {#member-__init__-2845c5cc298d28a5bbf7}

Initializes a new instance of the [ArchiveEntrySettings](/zip/python-net/aspose.zip.saving/archiveentrysettings/) class.

```python
def __init__(self, compression_settings: aspose.zip.saving.CompressionSettings | None = None, encryption_settings: aspose.zip.saving.EncryptionSettings | None = None) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`compression_settings`|[`aspose.zip.saving.CompressionSettings`](/zip/python-net/aspose.zip.saving/compressionsettings/) `\| None`|Settings for compression. Pass `None` for default deflate settings. <br/><br/>Can be one of these: <br/>• [DeflateCompressionSettings](/zip/python-net/aspose.zip.saving/deflatecompressionsettings/):<br/>• [StoreCompressionSettings](/zip/python-net/aspose.zip.saving/storecompressionsettings/):<br/>• [Bzip2CompressionSettings](/zip/python-net/aspose.zip.saving/bzip2compressionsettings/):<br/>• [LzmaCompressionSettings](/zip/python-net/aspose.zip.saving/lzmacompressionsettings/):<br/>• [PPMdCompressionSettings](/zip/python-net/aspose.zip.saving/ppmdcompressionsettings/):<br/>• [EnhancedDeflateCompressionSettings](/zip/python-net/aspose.zip.saving/enhanceddeflatecompressionsettings/):<br/>• [XzCompressionSettings](/zip/python-net/aspose.zip.saving/xzcompressionsettings/):<br/>• [ZstandardCompressionSettings](/zip/python-net/aspose.zip.saving/zstandardcompressionsettings/):<br/><br/><br/>|
|`encryption_settings`|[`aspose.zip.saving.EncryptionSettings`](/zip/python-net/aspose.zip.saving/encryptionsettings/) `\| None`|Settings for encryption. Pass `None` if no need to encrypt or decrypt. <br/><br/>Can be one of these: <br/>• [TraditionalEncryptionSettings](/zip/python-net/aspose.zip.saving/traditionalencryptionsettings/):<br/>• [AesEcryptionSettings](/zip/python-net/aspose.zip.saving/aesecryptionsettings/):<br/><br/><br/>|

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [ArchiveEntrySettings](/zip/python-net/aspose.zip.saving/archiveentrysettings/)

