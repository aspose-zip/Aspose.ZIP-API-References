---
title: extract_to_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 90
url: /python-net/aspose.zip.arj/arjarchive/extract_to_directory/
---

<a id="member-extract_to_directory"></a>

## ArjArchive.extract\_to\_directory method {#member-extract_to_directory-8a1cad4c5f3cb369a44a}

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
|`ValueError`|Thrown when the `arg0` is null.|
|`RuntimeError`|Archive has been disposed and cannot be used.|
|[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/)|In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.|
|[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/)|Checksum mismatch for headers or data. - or - Archive is corrupted.|
|`NotImplementedError`|Entry compressed with method 4.|

## See Also

* module [aspose.zip.arj](/zip/python-net/aspose.zip.arj/)
* class [ArjArchive](/zip/python-net/aspose.zip.arj/arjarchive/)

