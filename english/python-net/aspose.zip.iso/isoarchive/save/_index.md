---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.iso/isoarchive/save/
---

<a id="member-save"></a>

## save(stream, save\_options) {#member-save-7bbfd0e08ffa5f8010a3}

Saves the ISO image to the specified stream.

```python
def save(self, stream: typing.BinaryIO, save_options: aspose.zip.iso.IsoSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The stream where the ISO image will be saved.|
|`save_options`|[`aspose.zip.iso.IsoSaveOptions`](/zip/python-net/aspose.zip.iso/isosaveoptions/) `\| None`|Options to save ISO archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Thrown when the archive is not in editing mode.|
|`ValueError`|Thrown when the `stream` is `None`.|
|`ValueError`|Thrown when the `stream` is not writable.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`OSError`|An I/O error occurs.|

## save(path, save\_options) {#member-save-b5c2d7de78e1b910c734}

Saves the ISO image to the specified path.

```python
def save(self, path: str | os.PathLike[str], save_options: aspose.zip.iso.IsoSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The path where the ISO image will be saved.|
|`save_options`|[`aspose.zip.iso.IsoSaveOptions`](/zip/python-net/aspose.zip.iso/isosaveoptions/) `\| None`|Options to save ISO archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Thrown when the archive is not in editing mode.|
|`ValueError`|Thrown when the `path` is `None`.|
|`FileNotFoundError`|Thrown when the specified path is invalid, such as being on an unmapped drive.|
|`OSError`|Thrown when the file is already open.|
|`PermissionError`|Thrown when access to the file `path` is denied.|
|`OSError`|Thrown when the specified `path` exceeds the system-defined maximum length.|
|`RuntimeError`|Archive has been closed and cannot be used.|

## See Also

* module [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* class [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/)

