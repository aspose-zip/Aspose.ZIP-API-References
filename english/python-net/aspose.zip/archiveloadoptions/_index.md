---
title: ArchiveLoadOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 60
url: /python-net/aspose.zip/archiveloadoptions/
---

## ArchiveLoadOptions class

Options with which archive is loaded from a compressed file.

The ArchiveLoadOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-15bd677f2f1573259309"></a>`ArchiveLoadOptions() -> None`| |
### Properties
| Name | Description |
| :- | :- |
|[`cancellation_token (read: threading.Event \| None; write: threading.Event \| None)`](#member-cancellation_token-16355bcb05f263295529)|Gets or sets a cancellation token used to cancel the extraction operation.|
|[`decryption_password (read: str; write: str)`](#member-decryption_password-73db77ccea8e871f1ce3)|Gets or sets the password to decrypt entries.|
|<a id="member-encoding"></a><a id="member-encoding-b8d58ae58bcbe028fded"></a>`encoding (read: str; write: str)`|Gets or sets the encoding for entries' names.|
|[`entry_extraction_progressed (read: typing.Callable[[typing.Any, aspose.zip.ProgressCancelEventArgs], None]; write: typing.Callable[[typing.Any, aspose.zip.ProgressCancelEventArgs], None])`](#member-entry_extraction_progressed-2cebd177fb9e5bbe116c)|Gets or sets the delegate invoked when some bytes have been extracted.|
|<a id="member-entry_listed"></a><a id="member-entry_listed-14adbdae6ce8794728dc"></a>`entry_listed (read: typing.Callable[[typing.Any, aspose.zip.EntryEventArgs], None]; write: typing.Callable[[typing.Any, aspose.zip.EntryEventArgs], None])`|Gets or sets the delegate invoked when an entry listed within table of content.|
|<a id="member-forward_only"></a><a id="member-forward_only-95fbe405691eeee85cc8"></a>`forward_only (read: bool; write: bool)`|Archive is extracted from read-only stream.|
|<a id="member-skip_checksum_verification"></a><a id="member-skip_checksum_verification-614230fd2054ab7548ef"></a>`skip_checksum_verification (read: bool; write: bool)`|Get or set a value indicating whether checksum verification of ZIP entries be skipped and mismatch ignored. Default is false.|

<a id="member-cancellation_token"></a><a id="member-cancellation_token-16355bcb05f263295529"></a>

### `cancellation_token (read: threading.Event | None; write: threading.Event | None)`

#### Remarks

This property exists for .NET Framework 4.0 and above.

<a id="member-decryption_password"></a><a id="member-decryption_password-73db77ccea8e871f1ce3"></a>

### `decryption_password (read: str; write: str)`

#### See Also

[aspose.zip.ArchiveEntry.open](/zip/python-net/aspose.zip/archiveentry/#member-open-6f3acd7e75507ebcbcc4)

<a id="member-entry_extraction_progressed"></a><a id="member-entry_extraction_progressed-2cebd177fb9e5bbe116c"></a>

### `entry_extraction_progressed (read: typing.Callable[[typing.Any, aspose.zip.ProgressCancelEventArgs], None]; write: typing.Callable[[typing.Any, aspose.zip.ProgressCancelEventArgs], None])`

#### Remarks

Event sender is the [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance which extraction is progressed.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

