---
title: dictionary_size property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.saving/sevenziplzmacompressionsettings/dictionary_size/
---

<a id="member-dictionary_size"></a>

## SevenZipLZMACompressionSettings.dictionary\_size property {#member-dictionary_size-8da13d7be478bf7bf635}

Dictionary (history buffer) size indicates how many bytes of the recently processed uncompressed data is kept in memory. If not set, will be chosen accordingly to entry size. Must be between 4096 and 1073741824, or equal to zero for automatic detection based on entry size.

```python
@property
def dictionary_size(self) -> int:
    ...

@dictionary_size.setter
def dictionary_size(self, value: int) -> None:
    ...
```

### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM.

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [SevenZipLZMACompressionSettings](/zip/python-net/aspose.zip.saving/sevenziplzmacompressionsettings/)

