---
title: IVolumeStreamProvider
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.saving/ivolumestreamprovider/
---

## IVolumeStreamProvider class

Provider of streams for multi-volume archive composition.

The IVolumeStreamProvider type exposes the following members:

## Own members

### Methods
| Name | Description |
| :- | :- |
|[`get_next_volume() -> typing.BinaryIO`](#member-get_next_volume-7b569db8e6c058f5b2f8)|Provides the next stream for a volume of a split archive.|
|[`volume_completed(index: int, s: typing.BinaryIO, is_last: bool, /) -> None`](#member-volume_completed-b7749f94a4141b6e8133)|Called after a volume of a split (multivolume) archive has been written.|

<a id="member-get_next_volume"></a><a id="member-get_next_volume-7b569db8e6c058f5b2f8"></a>

### `get_next_volume() -> typing.BinaryIO`

#### Returns

The stream for the next volume.

<a id="member-volume_completed"></a><a id="member-volume_completed-b7749f94a4141b6e8133"></a>

### `volume_completed(index: int, s: typing.BinaryIO, is_last: bool, /) -> None`

#### Parameters

`index` — The number of volume written, starting from zero.

`s` — The destination stream the volume written to.

`is_last` — Whether the volume finishes the archive.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

