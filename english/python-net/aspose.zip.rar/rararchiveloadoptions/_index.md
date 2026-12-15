---
title: RarArchiveLoadOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip.rar/rararchiveloadoptions/
---

## RarArchiveLoadOptions class

Options with which [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) is loaded from a compressed file.

The RarArchiveLoadOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-1424d12c18a82efbed05"></a>`RarArchiveLoadOptions() -> None`|Initializes a new instance of the [RarArchiveLoadOptions](/zip/python-net/aspose.zip.rar/rararchiveloadoptions/) class.|
### Properties
| Name | Description |
| :- | :- |
|[`cancellation_token (read: threading.Event \| None; write: threading.Event \| None)`](#member-cancellation_token-16355bcb05f263295529)|Gets or sets a cancellation token used to cancel the extraction operation.|
|[`decryption_password (read: str; write: str)`](#member-decryption_password-73db77ccea8e871f1ce3)|Gets or sets the password to decrypt entries and entry names.|
|<a id="member-dictionary_storage_mode"></a><a id="member-dictionary_storage_mode-0d984598a55b4591d683"></a>`dictionary_storage_mode (read: aspose.zip.rar.RarDictionaryStorageMode; write: aspose.zip.rar.RarDictionaryStorageMode)`|Gets or sets how the RAR decompression dictionary is stored.|
|[`temporary_directory (read: str; write: str)`](#member-temporary_directory-2c61846c19c5f7d16f40)|Gets or sets the directory used for temporary dictionary files.|

<a id="member-cancellation_token"></a><a id="member-cancellation_token-16355bcb05f263295529"></a>

### `cancellation_token (read: threading.Event | None; write: threading.Event | None)`

#### Remarks

This property exists for .NET Framework 4.0 and above.

<a id="member-decryption_password"></a><a id="member-decryption_password-73db77ccea8e871f1ce3"></a>

### `decryption_password (read: str; write: str)`

#### See Also

[aspose.zip.rar.RarArchiveEntry.open](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-open-6f3acd7e75507ebcbcc4)

<a id="member-temporary_directory"></a><a id="member-temporary_directory-2c61846c19c5f7d16f40"></a>

### `temporary_directory (read: str; write: str)`

#### Remarks

The default is System.IO.Path.GetTempPath. A `null` or empty value also uses the system temporary directory.

### See Also

* namespace [aspose.zip.rar](/zip/python-net/aspose.zip.rar/)
* assembly [Aspose.Zip](/zip/python-net/)

