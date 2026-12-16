---
title: SevenZipEntrySettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/sevenzipentrysettings/__init__/
---

<a id="member-__init__"></a>

## SevenZipEntrySettings(compression\_settings, encryption\_settings) {#member-__init__-8837f4df8db48c25beeb}

Initializes a new instance of the [SevenZipEntrySettings](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/) class.

```python
def __init__(self, compression_settings: aspose.zip.saving.SevenZipCompressionSettings | None = None, encryption_settings: aspose.zip.saving.SevenZipEncryptionSettings | None = None) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`compression_settings`|[`aspose.zip.saving.SevenZipCompressionSettings`](/zip/python-net/aspose.zip.saving/sevenzipcompressionsettings/) `\| None`|Settings for compression. Pass `None` for default LZMA settings. <br/><br/>Can be one of these: <br/>• [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/):<br/>• [SevenZipLZMA2CompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzma2compressionsettings/):<br/>• [SevenZipBZip2CompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipbzip2compressionsettings/):<br/>• [SevenZipStoreCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipstorecompressionsettings/):<br/>• [SevenZipPPMdCompressionSettings](/zip/python-net/aspose.zip.saving/sevenzipppmdcompressionsettings/):<br/><br/><br/>|
|`encryption_settings`|[`aspose.zip.saving.SevenZipEncryptionSettings`](/zip/python-net/aspose.zip.saving/sevenzipencryptionsettings/) `\| None`|Settings for encryption. Pass `None` if no need to encrypt or decrypt. <br/><br/>Can be only one: <br/>• [SevenZipAESEncryptionSettings](/zip/python-net/aspose.zip.saving/sevenzipaesencryptionsettings/):<br/><br/><br/>|

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [SevenZipEntrySettings](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/)

