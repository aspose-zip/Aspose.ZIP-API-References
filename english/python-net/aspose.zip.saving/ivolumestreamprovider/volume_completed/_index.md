---
title: volume_completed method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.saving/ivolumestreamprovider/volume_completed/
---

<a id="member-volume_completed"></a>

## IVolumeStreamProvider.volume\_completed method {#member-volume_completed-b7749f94a4141b6e8133}

Called after a volume of a split (multivolume) archive has been written.

```python
def volume_completed(self, index: int, s: typing.BinaryIO, is_last: bool, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`index`|`int`|The number of volume written, starting from zero.|
|`s`|`typing.BinaryIO`|The destination stream the volume written to.|
|`is_last`|`bool`|Whether the volume finishes the archive.|

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [IVolumeStreamProvider](/zip/python-net/aspose.zip.saving/ivolumestreamprovider/)

