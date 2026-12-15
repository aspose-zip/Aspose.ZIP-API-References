---
title: Bzip2LoadOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.bzip2/bzip2loadoptions/
---

## Bzip2LoadOptions class

Options for loading [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/). Contains event raised on extraction.

The Bzip2LoadOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-80c21f5eed57a8bc9c5a"></a>`Bzip2LoadOptions() -> None`| |
### Properties
| Name | Description |
| :- | :- |
|[`cancellation_token (read: threading.Event \| None; write: threading.Event \| None)`](#member-cancellation_token-16355bcb05f263295529)|Gets or sets a cancellation token used to cancel the extraction operation.|
### Events
| Name | Description |
| :- | :- |
|[`extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`](#member-extraction_progressed-699c5923cfed0548dc25) ([subscription](/zip/python-net/#event-subscription))|Event raised invoked when some bytes have been extracted.|

<a id="member-cancellation_token"></a><a id="member-cancellation_token-16355bcb05f263295529"></a>

### `cancellation_token (read: threading.Event | None; write: threading.Event | None)`

#### Remarks

This property exists for .NET Framework 4.0 and above.

<a id="member-extraction_progressed"></a><a id="member-extraction_progressed-699c5923cfed0548dc25"></a>

### `extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`

#### Remarks

Event sender is the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) instance which extraction is progressed. The [aspose.zip.ProgressEventArgs.proceeded\_bytes](/zip/python-net/aspose.zip/progresseventargs/#member-proceeded_bytes-6c6f4c14ed5f96a08863) is the number of bytes after extraction.

### See Also

* namespace [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* assembly [Aspose.Zip](/zip/python-net/)

