---
title: delete_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.zip.shar/shararchive/delete_entry/
---

<a id="member-delete_entry"></a>

## delete\_entry(entry) {#member-delete_entry-6f0f4bd80363ada77959}

Removes the first occurrence of a specific entry from the entry list.

```python
def delete_entry(self, entry: aspose.zip.shar.SharEntry, /) -> aspose.zip.shar.SharArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`entry`|[`aspose.zip.shar.SharEntry`](/zip/python-net/aspose.zip.shar/sharentry/)|The entry to remove from the entries list.|

### Returns

Shar entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`entry` is `None`.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`RuntimeError`|This archive is opened for extraction.|

## delete\_entry(entry\_index) {#member-delete_entry-b9959f3d901e396831fc}

Removes the entry from the entry list by index.

```python
def delete_entry(self, entry_index: int, /) -> aspose.zip.shar.SharArchive:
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
|`RuntimeError`|Archive has been closed and cannot be used.|
|`RuntimeError`|This archive is opened for extraction.|

## See Also

* module [aspose.zip.shar](/zip/python-net/aspose.zip.shar/)
* class [SharArchive](/zip/python-net/aspose.zip.shar/shararchive/)

