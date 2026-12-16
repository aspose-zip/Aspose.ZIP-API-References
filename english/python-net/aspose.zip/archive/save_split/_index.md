---
title: save_split method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 140
url: /python-net/aspose.zip/archive/save_split/
---

<a id="member-save_split"></a>

## save\_split(volume\_stream\_provider, options) {#member-save_split-f4abcf134a4cdda3152a}

Saves a multi-volume archive to streams supplied by a volume provider.

```python
def save_split(self, volume_stream_provider: aspose.zip.saving.IVolumeStreamProvider, options: aspose.zip.saving.SplitArchiveSaveOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`volume_stream_provider`|[`aspose.zip.saving.IVolumeStreamProvider`](/zip/python-net/aspose.zip.saving/ivolumestreamprovider/)|The provider of destination streams for the archive volumes.|
|`options`|[`aspose.zip.saving.SplitArchiveSaveOptions`](/zip/python-net/aspose.zip.saving/splitarchivesaveoptions/)|Options for archive saving. [aspose.zip.saving.SplitArchiveSaveOptions.file\_name](/zip/python-net/aspose.zip.saving/splitarchivesaveoptions/file_name/#member-file_name-d818d2831dfb282c4ae3) is ignored.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`volume_stream_provider` or `options` is `None`.|
|`RuntimeError`|This archive was opened from an existing source, or the provider returns a `None` or non-writable stream.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|The archive uses XZ compression.|
|`RuntimeError`|The archive is closed.|

### Remarks

The supplied streams do not need to support seeking.

 

Each completed volume is flushed, passed to [aspose.zip.saving.IVolumeStreamProvider.volume\_completed](/zip/python-net/aspose.zip.saving/ivolumestreamprovider/volume_completed/#member-volume_completed-b7749f94a4141b6e8133), and then closed.

 

Cannot make an existing archive multi-volume. XZ compression is not supported by this overload because it requires seeking.

## save\_split(destination\_directory, options) {#member-save_split-aff1f846e373c43ab082}

Saves multi-volume archive to destination directory provided.

```python
def save_split(self, destination_directory: str | os.PathLike[str], options: aspose.zip.saving.SplitArchiveSaveOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_directory`|`str \| os.PathLike[str]`|The path to the directory where archive segments to be created.|
|`options`|[`aspose.zip.saving.SplitArchiveSaveOptions`](/zip/python-net/aspose.zip.saving/splitarchivesaveoptions/)|Options for archive saving, including file name.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|This archive was opened from the existing source.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|This archive is both compressed with XZ method and encrypted.|
|`ValueError`|`destination_directory` is `None`.|
|`ValueError`|`destination_directory` contains invalid characters such as ", &gt;, &lt;, or \|.|
|`OSError`|The specified path exceeds the system-defined maximum length.|
|`RuntimeError`|The archive is closed.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|

### Remarks

This method composes several (`n`) files filename.z01, filename.z02, ..., filename.z(n-1), filename.zip.

 

Cannot make existing archive multi-volume.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [Archive](/zip/python-net/aspose.zip/archive/)

