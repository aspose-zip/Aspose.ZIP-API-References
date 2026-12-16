---
title: save_split method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip.sevenzip/sevenziparchive/save_split/
---

<a id="member-save_split"></a>

## SevenZipArchive.save\_split method {#member-save_split-538896ebcfc31acad97e}

Saves multi-volume archive to destination directory provided.

```python
def save_split(self, arg0: str | os.PathLike[str], arg1: aspose.zip.saving.SplitSevenZipArchiveSaveOptions) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`str \| os.PathLike[str]`|The path to the directory where archive segments to be created.|
|`arg1`|[`aspose.zip.saving.SplitSevenZipArchiveSaveOptions`](/zip/python-net/aspose.zip.saving/splitsevenziparchivesaveoptions/)|Options for archive saving, including file name.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`arg0` is `None`.|
|`ValueError`|`arg0` contains invalid characters such as ", &gt;, &lt;, or \|.|
|`OSError`|The specified path exceeds the system-defined maximum length.|
|`RuntimeError`|Archive has been closed and cannot be used.|
|`EOFError`|Thrown when the end of the stream is reached before the expected number of bytes are read.|

### Remarks

This method composes several (`n`) files filename.7z.001, filename.7z.002, ..., filename.7z.(n).

## See Also

* module [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* class [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/)

