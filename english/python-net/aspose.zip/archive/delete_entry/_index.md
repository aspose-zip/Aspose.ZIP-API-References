---
title: delete_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip/archive/delete_entry/
---

<a id="member-delete_entry"></a>

## delete\_entry(entry) {#member-delete_entry-a5e9c05f229f5973ba43}

Removes the first occurrence of the specific entry from the entry list.

```python
def delete_entry(self, entry: aspose.zip.ArchiveEntry, /) -> aspose.zip.Archive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`entry`|[`aspose.zip.ArchiveEntry`](/zip/python-net/aspose.zip/archiveentry/)|The entry to remove from the entries list.|

### Returns

The archive with the entry deleted.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive is closed.|
|`RuntimeError`|Thrown when the entry deletion is not valid due to the current state of the archive.|

## delete\_entry(entry\_index) {#member-delete_entry-e273ce0cfb58c81d49e9}

Removes the entry from the entry list by index.

```python
def delete_entry(self, entry_index: int, /) -> aspose.zip.Archive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`entry_index`|`int`|The zero-based index of the entry to remove.|

### Returns

The archive with the entry deleted.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive is closed.|
|`ValueError`|`entry_index` is less than 0.-or- `entry_index` is equal to or greater than `Entries` count.|
|`RuntimeError`|Thrown when the entry deletion is not valid due to the current state of the archive.|

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [Archive](/zip/python-net/aspose.zip/archive/)

