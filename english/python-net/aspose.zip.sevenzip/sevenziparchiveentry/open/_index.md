---
title: open method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 100
url: /python-net/aspose.zip.sevenzip/sevenziparchiveentry/open/
---

<a id="member-open"></a>

## SevenZipArchiveEntry.open method {#member-open-6f3acd7e75507ebcbcc4}

Opens the entry for extraction and provides a stream with entry content.

```python
def open(self, password: str | None = None) -> typing.BinaryIO:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`password`|`str \| None`|Optional password for decryption.|

### Returns

The stream that represents the contents of the entry.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|The archive is not opened for extraction. - or - This entry is a directory.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Wrong data within the entry.|

### Remarks

Read from the stream to get the original content of a file. See examples section.

## See Also

* module [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* class [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/)

