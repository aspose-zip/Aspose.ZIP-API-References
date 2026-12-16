---
title: create_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip/archive/create_entry/
---

<a id="member-create_entry"></a>

## create\_entry(name, stream\_provider, new\_entry\_settings) {#member-create_entry-7e9b16ebc25d3f1ea679}

Create a single entry within the archive.

```python
def create_entry(self, name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> aspose.zip.ArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`stream_provider`|`typing.Callable[[], typing.BinaryIO]`|The method providing input stream for the entry.|
|`new_entry_settings`|[`aspose.zip.saving.ArchiveEntrySettings`](/zip/python-net/aspose.zip.saving/archiveentrysettings/) `\| None`|Compression and encryption settings used for added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) item.|

### Returns

Zip entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Thrown if the archive has been closed.|
|`ValueError`|Thrown when `name` is `None` or empty, or `stream_provider` is `None`.|
|`RuntimeError`|Thrown when the archive does not support entry addition.|

## create\_entry(name, source, new\_entry\_settings) {#member-create_entry-ee405e809ad41f92ca65}

Create a single entry within the archive.

```python
def create_entry(self, name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> aspose.zip.ArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source`|`typing.BinaryIO`|The input stream for the entry.|
|`new_entry_settings`|[`aspose.zip.saving.ArchiveEntrySettings`](/zip/python-net/aspose.zip.saving/archiveentrysettings/) `\| None`|Compression and encryption settings used for added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) item.|

### Returns

Zip entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Thrown if the archive has been closed.|
|`RuntimeError`|Thrown when the entry addition is not valid due to the current state of the archive.|

## create\_entry(name, source, new\_entry\_settings, file\_info) {#member-create_entry-1cd8db650281bef6b534}

Create a single entry within the archive.

```python
def create_entry(self, name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings, file_info: str | os.PathLike[str], /) -> aspose.zip.ArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source`|`typing.BinaryIO`|The input stream for the entry.|
|`new_entry_settings`|[`aspose.zip.saving.ArchiveEntrySettings`](/zip/python-net/aspose.zip.saving/archiveentrysettings/)|Compression and encryption settings used for added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) item.|
|`file_info`|`str \| os.PathLike[str]`|The metadata of file or folder to be compressed.|

### Returns

Zip entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Both `source` and `file_info` are `None` or `source` is `None` and `file_info` stands for directory.|
|`RuntimeError`|Thrown if the archive has been closed.|

### Remarks

The entry name is solely set within `name` parameter. The file name provided in `file_info` parameter does not affect the entry name.

 

`file_info` can refer to `pathlib.Path` if the entry is directory.

## create\_entry(name, path, open\_immediately, new\_entry\_settings) {#member-create_entry-e620fd70f02306a62975}

Create a single entry within the archive.

```python
def create_entry(self, name: str, path: str | os.PathLike[str], open_immediately: bool = False, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> aspose.zip.ArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`path`|`str \| os.PathLike[str]`|The fully qualified name of the new file, or the relative file name to be compressed.|
|`open_immediately`|`bool`|True, if open the file immediately, otherwise open the file on archive saving.|
|`new_entry_settings`|[`aspose.zip.saving.ArchiveEntrySettings`](/zip/python-net/aspose.zip.saving/archiveentrysettings/) `\| None`|Compression and encryption settings used for added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) item.|

### Returns

Zip entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`RuntimeError`|Thrown if the archive has been closed.|

### Remarks

The entry name is solely set within `name` parameter. The file name provided in `path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is saved.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [Archive](/zip/python-net/aspose.zip/archive/)

