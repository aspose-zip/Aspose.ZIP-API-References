---
title: LzipArchiveSettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lzip/lziparchivesettings/__init__/
---

<a id="member-__init__"></a>

## LzipArchiveSettings(dictionary\_size, max\_member\_size) {#member-__init__-7e414e395b30adf7a654}

Initializes a new instance of the [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/) with particular dictionary size.

```python
def __init__(self, dictionary_size: int, max_member_size: int = 62914560) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`dictionary_size`|`int`|Dictionary size for LZMA compression in bytes.|
|`max_member_size`|`int`|Maximum size of one member in lzip archive presented in bytes. The default value is 60 MB.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Thrown when dictionarySize is outside the allowable range of values.|

## See Also

* module [aspose.zip.lzip](/zip/python-net/aspose.zip.lzip/)
* class [LzipArchiveSettings](/zip/python-net/aspose.zip.lzip/lziparchivesettings/)

