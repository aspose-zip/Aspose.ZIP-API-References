---
title: AppleArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.apple/applearchive/__init__/
---

<a id="member-__init__"></a>

## AppleArchive(new\_entry\_settings) {#member-__init__-b7f5c4e767a4ed8f053d}

Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class with settings used for composed entries.

```python
def __init__(self, new_entry_settings: aspose.zip.apple.AppleArchiveEntrySettings | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`new_entry_settings`|[`aspose.zip.apple.AppleArchiveEntrySettings`](/zip/python-net/aspose.zip.apple/applearchiveentrysettings/) `\| None`|Settings used when composing a new Apple Archive.|

## AppleArchive(source\_stream, load\_options) {#member-__init__-2c3eeebeae0fd8c5b941}

Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, source_stream: typing.BinaryIO, load_options: aspose.zip.apple.AppleArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`source_stream`|`typing.BinaryIO`|The source of the archive.|
|`load_options`|[`aspose.zip.apple.AppleArchiveLoadOptions`](/zip/python-net/aspose.zip.apple/applearchiveloadoptions/) `\| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`source_stream` is `None`.|
|`ValueError`|`source_stream` is not seekable.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|`source_stream` is not a valid Apple Archive.|
|`EOFError`|The stream ends unexpectedly during parsing of the archive entries.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.apple.AppleArchive.extract\_to\_directory](/zip/python-net/aspose.zip.apple/applearchive/extract_to_directory/#member-extract_to_directory-1c74f84d04012752393d) and [aspose.zip.apple.AppleArchiveEntry.open](/zip/python-net/aspose.zip.apple/applearchiveentry/open/#member-open-4ef9083ee407a24c2366) methods for decompressing.

## AppleArchive(path, load\_options) {#member-__init__-dec1eae2383fd0ca6267}

Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class and composes an entry list can be extracted from the archive.

```python
def __init__(self, path: str | os.PathLike[str], load_options: aspose.zip.apple.AppleArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`path`|`str \| os.PathLike[str]`|The fully qualified or the relative path to the archive file.|
|`load_options`|[`aspose.zip.apple.AppleArchiveLoadOptions`](/zip/python-net/aspose.zip.apple/applearchiveloadoptions/) `\| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`path` is `None`.|
|`FileNotFoundError`|The file is not found.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|`path` is not a valid Apple Archive.|
|`EOFError`|The stream ends unexpectedly during parsing of the archive entries.|

### Remarks

This constructor does not decompress any entry. See [aspose.zip.apple.AppleArchive.extract\_to\_directory](/zip/python-net/aspose.zip.apple/applearchive/extract_to_directory/#member-extract_to_directory-1c74f84d04012752393d) and [aspose.zip.apple.AppleArchiveEntry.open](/zip/python-net/aspose.zip.apple/applearchiveentry/open/#member-open-4ef9083ee407a24c2366) methods for decompressing.

## See Also

* module [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* class [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/)

