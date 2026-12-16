---
title: delete_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.cpio/cpioarchive/delete_entry/
---

<a id="member-delete_entry"></a>

## delete\_entry(entry) {#member-delete_entry-4ae919b4dcc48861909c}

Removes the first occurrence of a specific entry from the entry list.

```python
def delete_entry(self, entry: aspose.zip.cpio.CpioEntry, /) -> aspose.zip.cpio.CpioArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`entry`|[`aspose.zip.cpio.CpioEntry`](/zip/python-net/aspose.zip.cpio/cpioentry/)|The entry to remove from the entries list.|

### Returns

Cpio entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`entry` is `None`.|
|`RuntimeError`|Archive has been closed and cannot be used.|

## delete\_entry(entry\_index) {#member-delete_entry-2e2d02dd3baba2308cc7}

Removes the entry from the entry list by index.

```python
def delete_entry(self, entry_index: int, /) -> aspose.zip.cpio.CpioArchive:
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

## See Also

* module [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* class [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/)

