---
title: ZstandardLoadOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.zstandard/zstandardloadoptions/
---

## ZstandardLoadOptions class

Options with which [ZstandardArchive](/zip/python-net/aspose.zip.zstandard/zstandardarchive/) is loaded from a compressed file. Contains event raised on extraction.

The ZstandardLoadOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-8be9900184baa33246bd"></a>`ZstandardLoadOptions() -> None`| |
### Properties
| Name | Description |
| :- | :- |
|[`cancellation_token (read: threading.Event \| None; write: threading.Event \| None)`](#member-cancellation_token-16355bcb05f263295529)|Gets or sets a cancellation token used to cancel the extraction operation.|
### Events
| Name | Description |
| :- | :- |
|[`extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`](#member-extraction_progressed-699c5923cfed0548dc25) ([subscription](/zip/python-net/#event-subscription))|Gets or sets the delegate invoked when some bytes have been extracted.|

<a id="member-cancellation_token"></a><a id="member-cancellation_token-16355bcb05f263295529"></a>

### `cancellation_token (read: threading.Event | None; write: threading.Event | None)`

#### Remarks

This property exists for .NET Framework 4.0 and above.

<a id="member-extraction_progressed"></a><a id="member-extraction_progressed-699c5923cfed0548dc25"></a>

### `extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`

#### Remarks

Event sender is the [ZstandardArchive](/zip/python-net/aspose.zip.zstandard/zstandardarchive/) instance which extraction is progressed.

### See Also

* namespace [aspose.zip.zstandard](/zip/python-net/aspose.zip.zstandard/)
* assembly [Aspose.Zip](/zip/python-net/)

