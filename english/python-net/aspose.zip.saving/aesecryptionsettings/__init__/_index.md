---
title: AesEcryptionSettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/aesecryptionsettings/__init__/
---

<a id="member-__init__"></a>

## AesEcryptionSettings(method) {#member-__init__-a8978a098ba37e01cedb}

Initializes a new instance of the [AesEcryptionSettings](/zip/python-net/aspose.zip.saving/aesecryptionsettings/) class without a password.

```python
def __init__(self, method: aspose.zip.saving.EncryptionMethod, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`method`|[`aspose.zip.saving.EncryptionMethod`](/zip/python-net/aspose.zip.saving/encryptionmethod/)|Algorithm option indicating block size of cipher.|

### Exceptions
| Exception | Description |
| :- | :- |
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|`method` is not one of [aspose.zip.saving.EncryptionMethod.AES128](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES128), [aspose.zip.saving.EncryptionMethod.AES192](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES192), or [aspose.zip.saving.EncryptionMethod.AES256](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES256).|

## AesEcryptionSettings(password, method) {#member-__init__-8886057523a24dd37179}

Initializes a new instance of the [AesEcryptionSettings](/zip/python-net/aspose.zip.saving/aesecryptionsettings/) class.

```python
def __init__(self, password: str, method: aspose.zip.saving.EncryptionMethod, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`password`|`str`|Password for encryption or decryption.|
|`method`|[`aspose.zip.saving.EncryptionMethod`](/zip/python-net/aspose.zip.saving/encryptionmethod/)|Algorithm option indicating block size of cipher.|

### Exceptions
| Exception | Description |
| :- | :- |
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|`method` is not one of [aspose.zip.saving.EncryptionMethod.AES128](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES128), [aspose.zip.saving.EncryptionMethod.AES192](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES192), or [aspose.zip.saving.EncryptionMethod.AES256](/zip/python-net/aspose.zip.saving/encryptionmethod/#member-AES256).|

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [AesEcryptionSettings](/zip/python-net/aspose.zip.saving/aesecryptionsettings/)

