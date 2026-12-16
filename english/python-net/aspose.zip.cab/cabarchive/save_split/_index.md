---
title: save_split method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 110
url: /python-net/aspose.zip.cab/cabarchive/save_split/
---

<a id="member-save_split"></a>

## CabArchive.save\_split method {#member-save_split-3198890c72ea7c95fb46}

Saves the archive as a linked set of CAB volumes in the destination directory.

```python
def save_split(self, arg0: str | os.PathLike[str], arg1: aspose.zip.cab.SplitCabSaveOptions) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`str \| os.PathLike[str]`|The existing directory where cabinet volumes will be created.|
|`arg1`|[`aspose.zip.cab.SplitCabSaveOptions`](/zip/python-net/aspose.zip.cab/splitcabsaveoptions/)|Options controlling volume names, size, checksums, and entry-source lifetime.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`arg0` or `arg1` is `None`.|
|`FileNotFoundError`|`arg0` does not exist.|
|`OSError`|A destination volume already exists or an I/O error occurs.|
|`RuntimeError`|The archive has been closed.|
|`RuntimeError`|The archive is prepared for extraction, or a CAB format limit is exceeded.|

### Remarks

For a file name of `volume`, this method creates volume1.cab, volume2.cab, ..., volume`n`.cab.

 

Existing volume files are not overwritten.

 

Volumes are written directly to their destination files without temporary files. Destination files may be incomplete until this method returns successfully. If saving fails, removal of volumes created by this call is attempted. Abrupt process termination may leave incomplete destination files.

## See Also

* module [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* class [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/)

