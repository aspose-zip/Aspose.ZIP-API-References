---
title: dictionary_size property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.lzma/lzmaarchivesettings/dictionary_size/
---

<a id="member-dictionary_size"></a>

## LzmaArchiveSettings.dictionary\_size property {#member-dictionary_size-8da13d7be478bf7bf635}

Dictionary (history buffer) size indicates how many bytes of the recently processed uncompressed data are kept in memory. If not set, will be chosen accordingly to entry size.

```python
@property
def dictionary_size(self) -> int:
    ...

@dictionary_size.setter
def dictionary_size(self, value: int) -> None:
    ...
```

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|The value is too small ot too big.|
|`ValueError`|The value is not a power of two or three times a power of two.|

### Remarks

The bigger the dictionary, usually the better the compression ratio is - but dictionaries larger than the uncompressed data are a waste of RAM. 

The disctionary size of LZMA archive must be either a power of two (2^n) or three times a power of two (3\*2^n).

## See Also

* module [aspose.zip.lzma](/zip/python-net/aspose.zip.lzma/)
* class [LzmaArchiveSettings](/zip/python-net/aspose.zip.lzma/lzmaarchivesettings/)

