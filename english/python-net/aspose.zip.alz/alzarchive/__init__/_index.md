---
title: AlzArchive constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.alz/alzarchive/__init__/
---

<a id="member-__init__"></a>

## AlzArchive(stream, load\_options) {#member-__init__-953743e9a0950edcd568}

Initializes a new instance of the [AlzArchive](/zip/python-net/aspose.zip.alz/alzarchive/) class from a stream.

```python
def __init__(self, stream: typing.BinaryIO, load_options: aspose.zip.alz.AlzArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The ALZ archive stream. The stream must support reading and seeking.|
|`load_options`|[`aspose.zip.alz.AlzArchiveLoadOptions`](/zip/python-net/aspose.zip.alz/alzarchiveloadoptions/) `\| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|stream is `None`.|

## AlzArchive(file\_path, load\_options) {#member-__init__-46a0958c16b693e881c6}

Initializes a new instance of the [AlzArchive](/zip/python-net/aspose.zip.alz/alzarchive/) class from a file path.

```python
def __init__(self, file_path: str | os.PathLike[str], load_options: aspose.zip.alz.AlzArchiveLoadOptions | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_path`|`str \| os.PathLike[str]`|Path to the ALZ archive file.|
|`load_options`|[`aspose.zip.alz.AlzArchiveLoadOptions`](/zip/python-net/aspose.zip.alz/alzarchiveloadoptions/) `\| None`|Options to load existing archive with.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|filePath is `None`.|
|`FileNotFoundError`|The file does not exist.|

## See Also

* module [aspose.zip.alz](/zip/python-net/aspose.zip.alz/)
* class [AlzArchive](/zip/python-net/aspose.zip.alz/alzarchive/)

