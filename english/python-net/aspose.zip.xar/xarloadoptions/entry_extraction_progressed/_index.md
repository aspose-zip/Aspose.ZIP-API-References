---
title: entry_extraction_progressed property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.xar/xarloadoptions/entry_extraction_progressed/
---

<a id="member-entry_extraction_progressed"></a>

## XarLoadOptions.entry\_extraction\_progressed property {#member-entry_extraction_progressed-dd8f4bff5900c0c2bb46}

Gets or sets the delegate invoked when some bytes have been extracted.

```python
@property
def entry_extraction_progressed(self) -> typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None]:
    ...

@entry_extraction_progressed.setter
def entry_extraction_progressed(self, value: typing.Callable[[typing.Any, aspose.zip.ProgressEventArgs], None]) -> None:
    ...
```

### Remarks

Event sender is the [XarFileEntry](/zip/python-net/aspose.zip.xar/xarfileentry/) instance which extraction is progressed.

## See Also

* module [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* class [XarLoadOptions](/zip/python-net/aspose.zip.xar/xarloadoptions/)

