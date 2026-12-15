---
title: XarLoadOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.xar/xarloadoptions/
---

## XarLoadOptions class

Options with which XAR archive is loaded from a compressed file.

The XarLoadOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-ed86cff72b4e8d15c393"></a>`XarLoadOptions() -> None`| |
### Properties
| Name | Description |
| :- | :- |
|[`cancellation_token (read: threading.Event \| None; write: threading.Event \| None)`](#member-cancellation_token-16355bcb05f263295529)|Gets or sets a cancellation token used to cancel the extraction operation.|
|[`entry_extraction_progressed (read: typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None]; write: typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None])`](#member-entry_extraction_progressed-dd8f4bff5900c0c2bb46)|Gets or sets the delegate invoked when some bytes have been extracted.|

<a id="member-cancellation_token"></a><a id="member-cancellation_token-16355bcb05f263295529"></a>

### `cancellation_token (read: threading.Event | None; write: threading.Event | None)`

#### Remarks

This property exists for .NET Framework 4.0 and above.

<a id="member-entry_extraction_progressed"></a><a id="member-entry_extraction_progressed-dd8f4bff5900c0c2bb46"></a>

### `entry_extraction_progressed (read: typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None]; write: typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None])`

#### Remarks

Event sender is the [XarFileEntry](/zip/python-net/aspose.zip.xar/xarfileentry/) instance which extraction is progressed.

### See Also

* namespace [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* assembly [Aspose.Zip](/zip/python-net/)

