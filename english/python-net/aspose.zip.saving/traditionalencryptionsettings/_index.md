---
title: TraditionalEncryptionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 280
url: /python-net/aspose.zip.saving/traditionalencryptionsettings/
---

## TraditionalEncryptionSettings class

Settings for traditional ZipCrypto algorithm within a ZIP archive.

**Inheritance:** [aspose.zip.saving.EncryptionSettings](/zip/python-net/aspose.zip.saving/encryptionsettings/)

The TraditionalEncryptionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-43cce19197d8bd1f22b8"></a>`TraditionalEncryptionSettings() -> None`|Initializes a new instance of the [TraditionalEncryptionSettings](/zip/python-net/aspose.zip.saving/traditionalencryptionsettings/) class without a password.|
|[`TraditionalEncryptionSettings(password: str, /) -> None`](#member-__init__-63132a491657e733aa33)|Initializes a new instance of the [TraditionalEncryptionSettings](/zip/python-net/aspose.zip.saving/traditionalencryptionsettings/) class.|
|[`TraditionalEncryptionSettings(password: str, encoding: str, /) -> None`](#member-__init__-c9adf03bae8688f5f7eb)|Initializes a new instance of the [TraditionalEncryptionSettings](/zip/python-net/aspose.zip.saving/traditionalencryptionsettings/) class with user defined encoding.|

## Inherited from [EncryptionSettings](/zip/python-net/aspose.zip.saving/encryptionsettings/)

### Properties
| Name | Description |
| :- | :- |
|[`method (read: aspose.zip.saving.EncryptionMethod)`](/zip/python-net/aspose.zip.saving/encryptionsettings/#member-method-c406c949ed86861821b3)|Gets the encryption algorithm.|
|[`password (read: str; write: str)`](/zip/python-net/aspose.zip.saving/encryptionsettings/#member-password-0a58cc82fded6a9b9d24)|Gets or sets password for encryption or decryption.|

<a id="member-__init__"></a><a id="member-__init__-63132a491657e733aa33"></a>

### `TraditionalEncryptionSettings(password: str, /) -> None`

#### Parameters

`password` — Password for encryption.

<a id="member-__init__-c9adf03bae8688f5f7eb"></a>

### `TraditionalEncryptionSettings(password: str, encoding: str, /) -> None`

#### Parameters

`password` — Password for encryption.

`encoding` — Encoding for password characters.

#### Remarks

Usage of this constructor is discouraged. Setting the encoding may contradict the standard and produce incompatible archive.

### Remarks

See section 6.0 at [ZIP format description](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

