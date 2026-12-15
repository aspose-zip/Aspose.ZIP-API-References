---
title: extract_to_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.iso/isoarchive/extract_to_directory/
---

<a id="member-extract_to_directory"></a>

## IsoArchive.extract\_to\_directory method {#member-extract_to_directory-8a1cad4c5f3cb369a44a}

Extracts all entries to the specified directory.

```python
def extract_to_directory(self, arg0: str | os.PathLike[str]) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`str \| os.PathLike[str]`|The directory to extract the entries to.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Thrown when the archive is in editing mode.|
|`ValueError`|Thrown when the `arg0` is null.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.|
|`RuntimeError`|Archive has been disposed and cannot be used.|

## See Also

* module [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* class [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/)

