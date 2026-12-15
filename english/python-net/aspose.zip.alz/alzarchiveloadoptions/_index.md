---
title: AlzArchiveLoadOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.alz/alzarchiveloadoptions/
---

## AlzArchiveLoadOptions class

Options with which ALZ archive is loaded from a compressed file.

The AlzArchiveLoadOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-b0b41114ebed51588945"></a>`AlzArchiveLoadOptions() -> None`| |
### Properties
| Name | Description |
| :- | :- |
|[`cancellation_token (read: threading.Event \| None; write: threading.Event \| None)`](#member-cancellation_token-16355bcb05f263295529)|Gets or sets a cancellation token used to cancel the extraction operation.|
|[`decryption_password (read: str; write: str)`](#member-decryption_password-73db77ccea8e871f1ce3)|Gets or sets the password to decrypt entries.|
|[`encoding (read: str; write: str)`](#member-encoding-b8d58ae58bcbe028fded)|Gets or sets the encoding for entries' names. Default is Korean Windows code page 949 (CP949).|
|<a id="member-skip_checksum_verification"></a><a id="member-skip_checksum_verification-614230fd2054ab7548ef"></a>`skip_checksum_verification (read: bool; write: bool)`|Gets or sets a value indicating whether checksum verification of ALZ entries be skipped and mismatch ignored. Default is false.|

<a id="member-cancellation_token"></a><a id="member-cancellation_token-16355bcb05f263295529"></a>

### `cancellation_token (read: threading.Event | None; write: threading.Event | None)`

#### Remarks

This property exists for .NET Framework 4.0 and above.

<a id="member-decryption_password"></a><a id="member-decryption_password-73db77ccea8e871f1ce3"></a>

### `decryption_password (read: str; write: str)`

#### See Also

[aspose.zip.alz.AlzEntry.open](/zip/python-net/aspose.zip.alz/alzentry/#member-open-6f3acd7e75507ebcbcc4)

<a id="member-encoding"></a><a id="member-encoding-b8d58ae58bcbe028fded"></a>

### `encoding (read: str; write: str)`

#### Remarks

ALZ archives historically store file names using the Korean Windows ANSI code page.

### See Also

* namespace [aspose.zip.alz](/zip/python-net/aspose.zip.alz/)
* assembly [Aspose.Zip](/zip/python-net/)

