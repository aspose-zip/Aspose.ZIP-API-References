---
title: IsoLoadOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip.iso/isoloadoptions/
---

## IsoLoadOptions class

Options with which [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) is loaded from a compressed file. Contains event raised on extraction.

The IsoLoadOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-45af5522ab0627458f5d"></a>`IsoLoadOptions() -> None`| |
### Properties
| Name | Description |
| :- | :- |
|<a id="member-cancellation_token"></a><a id="member-cancellation_token-16355bcb05f263295529"></a>`cancellation_token (read: threading.Event \| None; write: threading.Event \| None)`|Gets or sets a cancellation token used to cancel the extraction operation.|
|<a id="member-entry_extraction_progressed"></a><a id="member-entry_extraction_progressed-dd8f4bff5900c0c2bb46"></a>`entry_extraction_progressed (read: typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None]; write: typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None])`|Gets or sets the delegate invoked when some bytes have been extracted.|

### See Also

* namespace [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* assembly [Aspose.Zip](/zip/python-net/)

