---
title: Bzip2SaveOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.bzip2/bzip2saveoptions/
---

## Bzip2SaveOptions class

Options for saving a bzip2 archive.

The Bzip2SaveOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__-9428110c2978f41e4359"></a>`Bzip2SaveOptions() -> None`|Initializes a new instance of the [Bzip2SaveOptions](/zip/python-net/aspose.zip.bzip2/bzip2saveoptions/) class with default block size, equals to 9 hundred of kilobytes.|
|[`Bzip2SaveOptions(block_size: int, /) -> None`](#member-__init__-c49f0fa3f82f3a350b32)|Initializes a new instance of the [Bzip2SaveOptions](/zip/python-net/aspose.zip.bzip2/bzip2saveoptions/) class.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-block_size"></a><a id="member-block_size-37c3b287ff803dcd9d07"></a>`block_size (read: int)`|Block size in hundreds of kilobytes.|
|[`compression_threads (read: int; write: int)`](#member-compression_threads-b97448cdc75e8ca6c369)|Gets or sets compression thread count. If the value is greater than 1, multithreading compression will be used.|
### Events
| Name | Description |
| :- | :- |
|[`compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`](#member-compression_progressed-5d47e225cff8138f8470) ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream compressed.|

<a id="member-__init__"></a><a id="member-__init__-c49f0fa3f82f3a350b32"></a>

### `Bzip2SaveOptions(block_size: int, /) -> None`

#### Parameters

`block_size` — Block size in hundreds of kilobytes.

#### Raises

`ValueError` — Block size is not in valid range.

<a id="member-compression_threads"></a><a id="member-compression_threads-b97448cdc75e8ca6c369"></a>

### `compression_threads (read: int; write: int)`

#### Raises

`ValueError` — The number of threads is more than 100 or less than 1.

<a id="member-compression_progressed"></a><a id="member-compression_progressed-5d47e225cff8138f8470"></a>

### `compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`

#### Remarks

This event won't be raised when compressing in multithreaded mode.

### See Also

* namespace [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* assembly [Aspose.Zip](/zip/python-net/)

