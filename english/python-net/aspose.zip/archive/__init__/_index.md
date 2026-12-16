---
title: Archive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip/archive/__init__/
---

<a id="member-__init__"></a>

## Archive(new\_entry\_settings) {#member-__init__-5c93b72277d3b726b3f3}

Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class with optional settings for its entries.

```python
def __init__(self, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`new_entry_settings`|[`aspose.zip.saving.ArchiveEntrySettings`](/zip/python-net/aspose.zip.saving/archiveentrysettings/) `\| None`|Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items. If not specified, the most common Deflate compression without encryption would be used.|

## Archive(source\_stream, load\_options, new\_entry\_settings) {#member-__init__-50294b53b7ab6d729ebd}

Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.ArchiveLoadOptions | None = None, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|[`aspose.zip.ArchiveLoadOptions`](/zip/python-net/aspose.zip/archiveloadoptions/) `\| None`|Options to load existing archive with.|
|`new_entry_settings`|[`aspose.zip.saving.ArchiveEntrySettings`](/zip/python-net/aspose.zip.saving/archiveentrysettings/) `\| None`|Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items. If not specified, the most common Deflate compression without encryption would be used.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is not seekable, when loaded without [aspose.zip.ArchiveLoadOptions.forward\_only](/zip/python-net/aspose.zip/archiveloadoptions/forward_only/#member-forward_only-95fbe405691eeee85cc8) set.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Encryption header for AES contradicts WinZip compression method.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|Thrown when archive is loaded from read-only stream in evaluation mode.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.ArchiveEntry.open](/zip/python-net/aspose.zip/archiveentry/open/#member-open-6f3acd7e75507ebcbcc4) method for decompressing.

## Archive(path, load\_options, new\_entry\_settings) {#member-__init__-1cbf83f20f761e4f8625}

Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.ArchiveLoadOptions | None = None, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The fully qualified or the relative path to the archive file.|
|`load_options`|[`aspose.zip.ArchiveLoadOptions`](/zip/python-net/aspose.zip/archiveloadoptions/) `\| None`|Options to load existing archive with.|
|`new_entry_settings`|[`aspose.zip.saving.ArchiveEntrySettings`](/zip/python-net/aspose.zip.saving/archiveentrysettings/) `\| None`|Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items. If not specified, the most common Deflate compression without encryption would be used.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`FileNotFoundError`|The file is not found.|
|`FileNotFoundError`|The specified path is invalid, such as being on an unmapped drive.|
|`OSError`|The file is already open.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|The file is corrupted.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.ArchiveEntry.open](/zip/python-net/aspose.zip/archiveentry/open/#member-open-6f3acd7e75507ebcbcc4) method for decompressing.

## Archive(main\_segment, segments\_in\_order, load\_options) {#member-__init__-a2a702024740145aea5e}

Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class from multi-volume ZIP archive and composes an entry list can be extracted from the archive.

```python
def __init__(self, main_segment: str | os.PathLike[str], segments_in_order: typing.Sequence[str], load_options: aspose.zip.ArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`main_segment`|`str \| os.PathLike[str]`|Path to the last segment of multi-volume archive with the central directory. <br/><br/>Usually this segment has \*.zip extension and smaller than others.<br/><br/>|
|`segments_in_order`|`typing.Sequence[str]`|Paths to each segment but the last of multi-volume zip archive respecting order. <br/><br/>Usually they named filename.z01, filename.z02, ..., filename.z(n-1).<br/><br/>|
|`load_options`|[`aspose.zip.ArchiveLoadOptions`](/zip/python-net/aspose.zip/archiveloadoptions/) `\| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`EOFError`|Cannot load ZIP headers because provided files are corrupted.|
|`FileNotFoundError`|The specified path is invalid, (for example, it is on an unmapped drive).|
|`FileNotFoundError`|The file specified in path was not found.|
|`OSError`|An I/O error occurred while opening the file.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|`PermissionError`|Path specified a directory. -or- The caller does not have the required permission.|

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [Archive](/zip/python-net/aspose.zip/archive/)

