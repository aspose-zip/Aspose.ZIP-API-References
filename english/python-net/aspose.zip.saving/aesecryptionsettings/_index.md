---
title: AesEcryptionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/aesecryptionsettings/
---

## AesEcryptionSettings class

Settings for AES encryption and decryption algorithms within a ZIP archive.

**Inheritance:** [aspose.zip.saving.EncryptionSettings](/zip/python-net/aspose.zip.saving/encryptionsettings/)

The AesEcryptionSettings type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`AesEcryptionSettings(method: aspose.zip.saving.EncryptionMethod, /) -> None`](#member-__init__-a8978a098ba37e01cedb)|Initializes a new instance of the [AesEcryptionSettings](/zip/python-net/aspose.zip.saving/aesecryptionsettings/) class without a password.|
|[`AesEcryptionSettings(password: str, method: aspose.zip.saving.EncryptionMethod, /) -> None`](#member-__init__-8886057523a24dd37179)|Initializes a new instance of the [AesEcryptionSettings](/zip/python-net/aspose.zip.saving/aesecryptionsettings/) class.|

## Inherited from [EncryptionSettings](/zip/python-net/aspose.zip.saving/encryptionsettings/)

### Properties
| Name | Description |
| :- | :- |
|[`method (read: aspose.zip.saving.EncryptionMethod)`](/zip/python-net/aspose.zip.saving/encryptionsettings/#member-method-c406c949ed86861821b3)|Gets the encryption algorithm.|
|[`password (read: str; write: str)`](/zip/python-net/aspose.zip.saving/encryptionsettings/#member-password-0a58cc82fded6a9b9d24)|Gets or sets password for encryption or decryption.|

<a id="member-__init__"></a><a id="member-__init__-a8978a098ba37e01cedb"></a>

### `AesEcryptionSettings(method: aspose.zip.saving.EncryptionMethod, /) -> None`

#### Parameters

`method` — Algorithm option indicating block size of cipher.

#### Raises

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `method` is not one of [aspose.zip.saving.EncryptionMethod.AES128](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES128), [aspose.zip.saving.EncryptionMethod.AES192](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES192), or [aspose.zip.saving.EncryptionMethod.AES256](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES256).

<a id="member-__init__-8886057523a24dd37179"></a>

### `AesEcryptionSettings(password: str, method: aspose.zip.saving.EncryptionMethod, /) -> None`

#### Parameters

`password` — Password for encryption or decryption.

`method` — Algorithm option indicating block size of cipher.

#### Raises

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — `method` is not one of [aspose.zip.saving.EncryptionMethod.AES128](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES128), [aspose.zip.saving.EncryptionMethod.AES192](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES192), or [aspose.zip.saving.EncryptionMethod.AES256](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES256).

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

