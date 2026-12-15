---
title: open method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.rar/rararchiveentry/open/
---

<a id="member-open"></a>

## RarArchiveEntry.open method {#member-open-6f3acd7e75507ebcbcc4}

Opens the entry for extraction and provides a stream with decompressed entry content.

```python
def open(self, password: str | None = None) -> typing.BinaryIO:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`password`|`str \| None`|Optional password for decryption. It can also be set within [aspose.zip.rar.RarArchiveLoadOptions.decryption\_password](/zip/python-net/aspose.zip.rar/rararchiveloadoptions/decryption_password/#member-decryption_password-73db77ccea8e871f1ce3).|

### Returns

The stream that represents the contents of the entry.

### Remarks

Read from the stream to get the original content of a file. See examples section.

## See Also

* module [aspose.zip.rar](/zip/python-net/aspose.zip.rar/)
* class [RarArchiveEntry](/zip/python-net/aspose.zip.rar/rararchiveentry/)

