---
title: ParallelOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 130
url: /python-net/aspose.zip.saving/paralleloptions/
---

## ParallelOptions class

Options for parallel compression.

The ParallelOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-b3856fd2a8ff2690ac2a"></a>`ParallelOptions() -> None`| |
### Properties
| Name | Description |
| :- | :- |
|[`available_memory_size (read: int; write: int)`](#member-available_memory_size-ba95a80dec4e6474c30d)|Gets or sets memory estimate in megabytes available to accomodate compressed entries without a swap to disk. This value only makes sense if [aspose.zip.saving.ParallelOptions.parallel\_compress\_in\_memory](/zip/python-net/aspose.zip.saving/paralleloptions/#member-parallel_compress_in_memory-0c8225b15c25389f9365) setting is in [aspose.zip.saving.ParallelCompressionMode.AUTO](/zip/python-net/aspose.zip.saving/parallelcompressionmode/#member-AUTO) mode.|
|<a id="member-parallel_compress_in_memory"></a><a id="member-parallel_compress_in_memory-0c8225b15c25389f9365"></a>`parallel_compress_in_memory (read: aspose.zip.saving.ParallelCompressionMode; write: aspose.zip.saving.ParallelCompressionMode)`|Gets or sets value indicating how parallel approach to be used.|

<a id="member-available_memory_size"></a><a id="member-available_memory_size-ba95a80dec4e6474c30d"></a>

### `available_memory_size (read: int; write: int)`

#### Remarks

This value is used to calculate the biggest size of entry that can be compressed in parallel with others. All entries above the calculated threshold will be compressed sequentially. It is safe to have [aspose.zip.saving.ParallelOptions.available\_memory\_size](/zip/python-net/aspose.zip.saving/paralleloptions/#member-available_memory_size-ba95a80dec4e6474c30d) property as big as free RAM and even bigger. By default, it is assumed you have at least 200MB per CPU core.

### Remarks

These options manage simultaneous compression by several CPU cores.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

