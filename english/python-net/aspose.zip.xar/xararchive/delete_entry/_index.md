---
title: delete_entry method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.xar/xararchive/delete_entry/
---

<a id="member-delete_entry"></a>

## XarArchive.delete\_entry method {#member-delete_entry-550fa83327d90694208d}

Removes the first occurrence of a specific entry from the entry list.

```python
def delete_entry(self, arg0: aspose.zip.xar.XarEntry) -> aspose.zip.xar.XarArchive:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|[`aspose.zip.xar.XarEntry`](/zip/python-net/aspose.zip.xar/xarentry/)|The entry to remove from the entries list.|

### Returns

Xar entry instance.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`arg0` is `None`.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`RuntimeError`|The archive is not opened for extraction.|

## See Also

* module [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* class [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/)

