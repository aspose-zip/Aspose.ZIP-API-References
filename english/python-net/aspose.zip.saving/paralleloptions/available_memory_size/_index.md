---
title: available_memory_size property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.saving/paralleloptions/available_memory_size/
---

<a id="member-available_memory_size"></a>

## ParallelOptions.available\_memory\_size property {#member-available_memory_size-ba95a80dec4e6474c30d}

Gets or sets memory estimate in megabytes available to accomodate compressed entries without a swap to disk. This value only makes sense if [aspose.zip.saving.ParallelOptions.parallel\_compress\_in\_memory](/zip/python-net/aspose.zip.saving/paralleloptions/parallel_compress_in_memory/#member-parallel_compress_in_memory-0c8225b15c25389f9365) setting is in [aspose.zip.saving.ParallelCompressionMode.AUTO](/zip/python-net/aspose.zip.saving/parallelcompressionmode/#member-AUTO) mode.

```python
@property
def available_memory_size(self) -> int:
    ...

@available_memory_size.setter
def available_memory_size(self, value: int) -> None:
    ...
```

### Remarks

This value is used to calculate the biggest size of entry that can be compressed in parallel with others. All entries above the calculated threshold will be compressed sequentially. It is safe to have [aspose.zip.saving.ParallelOptions.available\_memory\_size](/zip/python-net/aspose.zip.saving/paralleloptions/available_memory_size/#member-available_memory_size-ba95a80dec4e6474c30d) property as big as free RAM and even bigger. By default, it is assumed you have at least 200MB per CPU core.

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [ParallelOptions](/zip/python-net/aspose.zip.saving/paralleloptions/)

