---
title: entry_extraction_progressed property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.iso/isoloadoptions/entry_extraction_progressed/
---

<a id="member-entry_extraction_progressed"></a>

## IsoLoadOptions.entry\_extraction\_progressed property {#member-entry_extraction_progressed-dd8f4bff5900c0c2bb46}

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

Event sender is the [IsoEntry](/zip/python-net/aspose.zip.iso/isoentry/) instance which extraction is progressed.

## See Also

* module [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* class [IsoLoadOptions](/zip/python-net/aspose.zip.iso/isoloadoptions/)

