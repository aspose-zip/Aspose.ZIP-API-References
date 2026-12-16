---
title: create_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.sevenzip/sevenziparchive/create_entry/
---

<a id="member-create_entry"></a>

## create\_entry(name, stream\_provider, new\_entry\_settings) {#member-create_entry-401ead9294baca6358cd}

Create a single entry within the archive.

```python
def create_entry(self, name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.saving.SevenZipEntrySettings | None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`stream_provider`|`typing.Callable[[], typing.BinaryIO]`|The method providing input stream for the entry.|
|`new_entry_settings`|[`aspose.zip.saving.SevenZipEntrySettings`](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/) `\| None`|Compression and encryption settings used for added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) item. Individual compression settings is ignored in case of solid compression, see [aspose.zip.saving.SevenZipEntrySettings.solid](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/solid/#member-solid-7696b88b7beee830e149).|

### Returns

SevenZip entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive is instantiated for decompression|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`ValueError`|The `name` is `None` or empty.|

## create\_entry(name, source, new\_entry\_settings) {#member-create_entry-92cb843c027adce9ca1b}

Create a single entry within the archive.

```python
def create_entry(self, name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings | None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source`|`typing.BinaryIO`|The input stream for the entry.|
|`new_entry_settings`|[`aspose.zip.saving.SevenZipEntrySettings`](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/) `\| None`|Compression and encryption settings used for added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) item. Individual compression settings is ignored in case of solid compression, see [aspose.zip.saving.SevenZipEntrySettings.solid](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/solid/#member-solid-7696b88b7beee830e149).|

### Returns

Zip entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been closed and cannot be used.|
|`ValueError`|The `name` is `None` or empty.|

## create\_entry(name, source, new\_entry\_settings, file\_info) {#member-create_entry-be553c023dd1ad33bddf}

Create a single entry within the archive.

```python
def create_entry(self, name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings, file_info: str | os.PathLike[str], /) -> aspose.zip.sevenzip.SevenZipArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source`|`typing.BinaryIO`|The input stream for the entry.|
|`new_entry_settings`|[`aspose.zip.saving.SevenZipEntrySettings`](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/)|Compression and encryption settings used for added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) item. Individual compression settings is ignored in case of solid compression, see [aspose.zip.saving.SevenZipEntrySettings.solid](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/solid/#member-solid-7696b88b7beee830e149).|
|`file_info`|`str \| os.PathLike[str]`|The metadata of file or folder to be compressed.|

### Returns

SevenZip entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Both `source` and `file_info` are `None` or `source` is `None` and `file_info` stands for directory.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`ValueError`|The `name` is `None` or empty. - or - Passwords for content and for archive header differ.|

### Remarks

The entry name is solely set within `name` parameter. The file name provided in `file_info` parameter does not affect the entry name.

 

`file_info` can refer to `pathlib.Path` if the entry is directory.

## create\_entry(name, path, open\_immediately, new\_entry\_settings) {#member-create_entry-49c1af2bfce529b882de}

Create a single entry within the archive.

```python
def create_entry(self, name: str, path: str | os.PathLike[str], open_immediately: bool = False, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings | None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`path`|`str \| os.PathLike[str]`|The fully qualified name of the new file, or the relative file name to be compressed.|
|`open_immediately`|`bool`|True, if open the file immediately, otherwise open the file on archive saving.|
|`new_entry_settings`|[`aspose.zip.saving.SevenZipEntrySettings`](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/) `\| None`|Compression and encryption settings used for added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) item. Individual compression settings is ignored in case of solid compression, see [aspose.zip.saving.SevenZipEntrySettings.solid](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/solid/#member-solid-7696b88b7beee830e149).|

### Returns

Zip entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`ValueError`|The `path` is empty, contains only white spaces, or contains invalid characters. - or - The `name` is `None` or empty.|
|`PermissionError`|Access to file `path` is denied.|
|`OSError`|The specified `path`, file name, or both exceed the system-defined maximum length.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|File at `path` contains a colon (:) in the middle of the string.|

### Remarks

The entry name is solely set within `name` parameter. The file name provided in `path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is saved.

## See Also

* module [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* class [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/)

