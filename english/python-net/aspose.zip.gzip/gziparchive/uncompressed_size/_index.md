---
title: uncompressed_size property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 60
url: /python-net/aspose.zip.gzip/gziparchive/uncompressed_size/
---

<a id="member-uncompressed_size"></a>

## GzipArchive.uncompressed\_size property {#member-uncompressed_size-07c6c5de087a1e5fa2a0}

Gets size of an original file.

```python
@property
def uncompressed_size(self) -> int:
    ...
```

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|Archive has been disposed and cannot be used.|

### Remarks

During decompression, this property may contain incorrect size. If the uncompressed file size exceeds 4GB, this property will give a wrong value due to the 32-bit limit in header.

## See Also

* module [aspose.zip.gzip](/zip/python-net/aspose.zip.gzip/)
* class [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/)

