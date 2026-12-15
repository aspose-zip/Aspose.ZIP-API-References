---
title: PPMdCompressionSettings constructor
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.saving/ppmdcompressionsettings/__init__/
---

<a id="member-__init__"></a>

## PPMdCompressionSettings() {#member-__init__-d0aa4ea45299a8612548}

Initializes a new instance of the [PPMdCompressionSettings](/zip/python-net/aspose.zip.saving/ppmdcompressionsettings/) class with default model order and sub-allocator size.

```python
def __init__(self) -> None:
    ...
```

### Remarks

The default model order is 8, and the sub-allocator size is 50MB.

## PPMdCompressionSettings(model\_order, suballocator\_size) {#member-__init__-6735dbf0dd326633ebcb}

Initializes a new instance of the [PPMdCompressionSettings](/zip/python-net/aspose.zip.saving/ppmdcompressionsettings/) class.

```python
def __init__(self, model_order: int, suballocator_size: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`model_order`|`int`|Order of the model.|
|`suballocator_size`|`int`|Memory size in MB suballocator may consume.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`model_order` is not between 2 and 16. - or - `suballocator_size` is not between 1 and 256.|

### Remarks

Bigger model orders almost surely results in better compression and surely more memory and CPU usage.

 

The PPMd algorithm might need a lot of memory, especially when used on large files and/or used with large model order. If ppmd needs more memory than you give it, the compression will be worse.

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [PPMdCompressionSettings](/zip/python-net/aspose.zip.saving/ppmdcompressionsettings/)

