---
title: create_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.apple/applearchive/create_entry/
---

<a id="member-create_entry"></a>

## create\_entry(name, source) {#member-create_entry-275c2a8235ffcd276f54}

Creates a single entry within the archive.

```python
def create_entry(self, name: str, source: typing.BinaryIO, /) -> aspose.zip.apple.AppleArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`source`|`typing.BinaryIO`|The input stream for the entry.|

### Returns

Apple Archive entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive has been disposed.|
|`ValueError`|`name` is empty.|
|`ValueError`|`source` is `null`.|

## create\_entry(name, path, open\_immediately) {#member-create_entry-957f20e96be8549cf6dc}

Creates a single entry within the archive.

```python
def create_entry(self, name: str, path: str | os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.apple.AppleArchiveEntry:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`name`|`str`|The name of the entry.|
|`path`|`str \| os.PathLike[str]`|The path to the file to compress.|
|`open_immediately`|`bool`|True, if open the file immediately, otherwise open the file on archive saving.|

### Returns

Apple Archive entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive has been disposed.|
|`ValueError`|`name` is empty.|
|`ValueError`|`path` is `null`.|

## See Also

* module [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* class [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/)

