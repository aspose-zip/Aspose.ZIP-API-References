---
title: save method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.xar/xararchive/save/
---

<a id="member-save"></a>

## save(output, save\_options) {#member-save-27e4f1d36bdd63dcba12}

Saves archive to the stream provided.

```python
def save(self, output: typing.BinaryIO, save_options: aspose.zip.xar.XarSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`output`|`typing.BinaryIO`|Destination stream.|
|`save_options`|[`aspose.zip.xar.XarSaveOptions`](/zip/python-net/aspose.zip.xar/xarsaveoptions/) `\| None`|Options to save xar archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`output` is `None`.|
|`ValueError`|`output`Is not writable/readable or not seekable.|
|`RuntimeError`|Impossible to modify xar archive.|
|`RuntimeError`|Archive has been closed and cannot be used.|

## save(destination\_file\_name, save\_options) {#member-save-a789542d468a17038173}

Saves archive to the destination file provided.

```python
def save(self, destination_file_name: str | os.PathLike[str], save_options: aspose.zip.xar.XarSaveOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_file_name`|`str \| os.PathLike[str]`|The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.|
|`save_options`|[`aspose.zip.xar.XarSaveOptions`](/zip/python-net/aspose.zip.xar/xarsaveoptions/) `\| None`|Options to save xar archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination_file_name` is `None`.|
|`RuntimeError`|Impossible to modify xar archive.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`OSError`|An I/O error occurred while opening the file.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`PermissionError`|`destination_file_name` specified a file that is read-only. -or- `destination_file_name` specified a directory. -or- The caller does not have the required permission.|

## See Also

* module [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* class [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/)

