---
title: entry_extraction_progressed property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip/archiveloadoptions/entry_extraction_progressed/
---

<a id="member-entry_extraction_progressed"></a>

## ArchiveLoadOptions.entry\_extraction\_progressed property {#member-entry_extraction_progressed-2cebd177fb9e5bbe116c}

Gets or sets the delegate invoked when some bytes have been extracted.

```python
@property
def entry_extraction_progressed(self) -> typing.Callable[[typing.Any, aspose.zip.ProgressCancelEventArgs], None]:
    ...

@entry_extraction_progressed.setter
def entry_extraction_progressed(self, value: typing.Callable[[typing.Any, aspose.zip.ProgressCancelEventArgs], None]) -> None:
    ...
```

### Remarks

Event sender is the [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance which extraction is progressed.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [ArchiveLoadOptions](/zip/python-net/aspose.zip/archiveloadoptions/)

