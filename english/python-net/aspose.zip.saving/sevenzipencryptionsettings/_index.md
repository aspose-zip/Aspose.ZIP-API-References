---
title: SevenZipEncryptionSettings
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 190
url: /python-net/aspose.zip.saving/sevenzipencryptionsettings/
---

## SevenZipEncryptionSettings class

Base class for settings for several 7z encryption methods.

The SevenZipEncryptionSettings type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|[`encrypt_header (read: bool; write: bool)`](#member-encrypt_header-440b569863e50d86d969)|Gets or sets a value indicating header encryption.|
|<a id="member-password"></a><a id="member-password-0a58cc82fded6a9b9d24"></a>`password (read: str; write: str)`|Gets or sets password for encryption or decryption.|

<a id="member-encrypt_header"></a><a id="member-encrypt_header-440b569863e50d86d969"></a>

### `encrypt_header (read: bool; write: bool)`

#### Remarks

This setting is equivalent `-mhe=on` switch of 7-Zip tool. Currently, it is incompatible with header compression.

### Remarks

The AES-256 is the only possible encryption method for 7z archive. So the [SevenZipAESEncryptionSettings](/zip/python-net/aspose.zip.saving/sevenzipaesencryptionsettings/) is the only implementation.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

