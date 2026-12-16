---
title: delete_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.tar/tararchive/delete_entry/
---

<a id="member-delete_entry"></a>

## delete\_entry(entry) {#member-delete_entry-e07e3367d13da1d6d654}

Removes the first occurrence of a specific entry from the entry list.

```python
def delete_entry(self, entry: aspose.zip.tar.TarEntry, /) -> aspose.zip.tar.TarArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`entry`|[`aspose.zip.tar.TarEntry`](/zip/python-net/aspose.zip.tar/tarentry/)|The entry to remove from the entries list.|

### Returns

The archive with the entry deleted.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been closed and cannot be used|

## delete\_entry(entry\_index) {#member-delete_entry-15cb3111a092b3dd9b12}

Removes the entry from the entry list by index.

```python
def delete_entry(self, entry_index: int, /) -> aspose.zip.tar.TarArchive:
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
|`ValueError`|`entry_index` is less than 0.-or- `entry_index` is equal to or greater than `Entries` count.|
|`RuntimeError`|Archive has been closed and cannot be used|

## See Also

* module [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* class [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/)

