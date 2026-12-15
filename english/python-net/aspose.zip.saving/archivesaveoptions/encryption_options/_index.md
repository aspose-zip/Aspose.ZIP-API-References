---
title: encryption_options property
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 60
url: /python-net/aspose.zip.saving/archivesaveoptions/encryption_options/
---

<a id="member-encryption_options"></a>

## ArchiveSaveOptions.encryption\_options property {#member-encryption_options-6b6ebb40e5babe35aea7}

Gets of sets encryption settings for saving existing ZIP archive.

```python
@property
def encryption_options(self) -> aspose.zip.saving.EncryptionSettings:
    ...

@encryption_options.setter
def encryption_options(self, value: aspose.zip.saving.EncryptionSettings) -> None:
    ...
```

### Remarks

Do not use this options for regular composition of encrypted archive, use [aspose.zip.saving.ArchiveEntrySettings.encryption\_settings](/zip/python-net/aspose.zip.saving/archiveentrysettings/encryption_settings/#member-encryption_settings-9521d797e305ebfe97c5) instead.

 

Not compatible with [aspose.zip.saving.ArchiveSaveOptions.data\_descriptor\_policy](/zip/python-net/aspose.zip.saving/archivesaveoptions/data_descriptor_policy/#member-data_descriptor_policy-63156cf42b2a3831922f) having value [aspose.zip.saving.ZipDataDescriptorPolicy.FOR\_ALL\_FILE\_ENTRIES](/zip/python-net/aspose.zip.saving/zipdatadescriptorpolicy/#member-FOR_ALL_FILE_ENTRIES)

## See Also

* module [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* class [ArchiveSaveOptions](/zip/python-net/aspose.zip.saving/archivesaveoptions/)

