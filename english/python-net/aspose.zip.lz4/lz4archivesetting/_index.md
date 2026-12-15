---
title: Lz4ArchiveSetting
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.lz4/lz4archivesetting/
---

## Lz4ArchiveSetting class

Settings for LZ4 archive composition.

The Lz4ArchiveSetting type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-2822e9800a0d9642fa27"></a>`Lz4ArchiveSetting() -> None`|Initializes a new instance of the [Lz4ArchiveSetting](/zip/python-net/aspose.zip.lz4/lz4archivesetting/) with default parameters.|
### Properties
| Name | Description |
| :- | :- |
|[`include_block_checksum (read: bool; write: bool)`](#member-include_block_checksum-8aa7aba70ed26f72ca3b)|Gets or sets a value indicating whether to include compressed xxh32 hash at the end of compressed block.|
|[`include_content_checksum (read: bool; write: bool)`](#member-include_content_checksum-da1e2fe5001524a7ef31)|Gets or sets a value indicating whether to include content xxh32 hash at the end of LZ4 archive.|
|[`include_content_size (read: bool; write: bool)`](#member-include_content_size-d9692465a0148024d568)|Gets or sets a value indicating whether to include the content size in the frame.|

<a id="member-include_block_checksum"></a><a id="member-include_block_checksum-8aa7aba70ed26f72ca3b"></a>

### `include_block_checksum (read: bool; write: bool)`

#### Remarks

Default is false.

<a id="member-include_content_checksum"></a><a id="member-include_content_checksum-da1e2fe5001524a7ef31"></a>

### `include_content_checksum (read: bool; write: bool)`

#### Remarks

Default is true.

<a id="member-include_content_size"></a><a id="member-include_content_size-d9692465a0148024d568"></a>

### `include_content_size (read: bool; write: bool)`

#### Remarks

Default is false. Applied when the source stream is seekable.

### See Also

* namespace [aspose.zip.lz4](/zip/python-net/aspose.zip.lz4/)
* assembly [Aspose.Zip](/zip/python-net/)

