---
title: create_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 80
url: /python-net/aspose.zip.cab/cabarchive/create_entry/
---

<a id="member-create_entry"></a>

## create\_entry(name, stream\_provider, new\_entry\_settings) {#member-create_entry-7069280cff33e75c59c6}

Create a single entry within the archive.

```python
def create_entry(self, name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.cab.CabEntrySettings | None = None, /) -> aspose.zip.cab.CabEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`stream_provider`|`typing.Callable[[], typing.BinaryIO]`|The method providing input stream for the entry.|
|`new_entry_settings`|[`aspose.zip.cab.CabEntrySettings`](/zip/python-net/aspose.zip.cab/cabentrysettings/) `\| None`|Compression and encryption settings used for added [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/) item.|

### Returns

CAB entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive is instantiated for decompression. - or - The number of files has reached the limit.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`ValueError`|The `name` is `None` or empty.|

## create\_entry(name, source, new\_entry\_settings) {#member-create_entry-ffac14ad677cfb0801ca}

Create a single entry within the archive.

```python
def create_entry(self, name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.cab.CabEntrySettings | None = None, /) -> aspose.zip.cab.CabEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source`|`typing.BinaryIO`|The input stream for the entry.|
|`new_entry_settings`|[`aspose.zip.cab.CabEntrySettings`](/zip/python-net/aspose.zip.cab/cabentrysettings/) `\| None`|Compression and encryption settings used for added [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/) item.|

### Returns

Cab entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been closed and cannot be used.|
|`RuntimeError`|The archive is prepared for extraction and cannot add entries.|
|`ValueError`|`name` is `None`.|

## create\_entry(name, path, new\_entry\_settings) {#member-create_entry-71e2deeefd8c7ece019f}

Create a single entry within the archive.

```python
def create_entry(self, name: str, path: str | os.PathLike[str], new_entry_settings: aspose.zip.cab.CabEntrySettings | None = None, /) -> aspose.zip.cab.CabEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`path`|`str \| os.PathLike[str]`|The fully qualified name of the new file, or the relative file name to be compressed.|
|`new_entry_settings`|[`aspose.zip.cab.CabEntrySettings`](/zip/python-net/aspose.zip.cab/cabentrysettings/) `\| None`|Compression and encryption settings used for added [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/) item.|

### Returns

Cab entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`RuntimeError`|The archive is prepared for extraction and cannot add entries.|

### Remarks

The entry name is solely set within `name` parameter. The file name provided in `path` parameter does not affect the entry name.

## See Also

* module [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* class [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/)

