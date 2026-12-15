---
title: ArchiveSaveOptions
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.saving/archivesaveoptions/
---

## ArchiveSaveOptions class

Options for saving a ZIP archive.

The ArchiveSaveOptions type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-5109b0346781b8075138"></a>`ArchiveSaveOptions() -> None`| |
### Properties
| Name | Description |
| :- | :- |
|<a id="member-archive_comment"></a><a id="member-archive_comment-047502f2061e8ec66525"></a>`archive_comment (read: str; write: str)`|Gets or sets optional comment for the Zip file.|
|<a id="member-close_entry_source"></a><a id="member-close_entry_source-88c258adcd3b011d469a"></a>`close_entry_source (read: bool; write: bool)`|Gets or sets a value indicating whether entries' sources should be closed right after an entry has been compressed.|
|[`data_descriptor_policy (read: aspose.zip.saving.ZipDataDescriptorPolicy; write: aspose.zip.saving.ZipDataDescriptorPolicy)`](#member-data_descriptor_policy-63156cf42b2a3831922f)|Gets or sets settings for Data Descriptor emission.|
|[`encoding (read: str; write: str)`](#member-encoding-b8d58ae58bcbe028fded)|Gets or sets encoding for converting file names and other strings to bytes.|
|[`encryption_options (read: aspose.zip.saving.EncryptionSettings; write: aspose.zip.saving.EncryptionSettings)`](#member-encryption_options-6b6ebb40e5babe35aea7)|Gets of sets encryption settings for saving existing ZIP archive.|
|<a id="member-events_bag"></a><a id="member-events_bag-06dcc92984765c275bd2"></a>`events_bag (read: aspose.zip.saving.EventsBag; write: aspose.zip.saving.EventsBag)`|Gets or sets container of events raising on archive saving.|
|[`parallel_options (read: aspose.zip.saving.ParallelOptions; write: aspose.zip.saving.ParallelOptions)`](#member-parallel_options-d68094df53d85c46bb59)|Gets or sets settings for parallel compression.|
|[`self_extractor_options (read: aspose.zip.saving.SelfExtractorOptions; write: aspose.zip.saving.SelfExtractorOptions)`](#member-self_extractor_options-8ab012ed838831248829)|Gets or sets settings for self extracted archive.|

<a id="member-data_descriptor_policy"></a><a id="member-data_descriptor_policy-63156cf42b2a3831922f"></a>

### `data_descriptor_policy (read: aspose.zip.saving.ZipDataDescriptorPolicy; write: aspose.zip.saving.ZipDataDescriptorPolicy)`

#### Remarks

Default option is always present data descriptor. 

[aspose.zip.saving.ZipDataDescriptorPolicy.FOR\_ALL\_FILE\_ENTRIES](/zip/python-net/aspose.zip.saving/zipdatadescriptorpolicy/#member-FOR_ALL_FILE_ENTRIES) is not compatible with archive encryption.

<a id="member-encoding"></a><a id="member-encoding-b8d58ae58bcbe028fded"></a>

### `encoding (read: str; write: str)`

#### Remarks

If not set, code page 437 will be used.

<a id="member-encryption_options"></a><a id="member-encryption_options-6b6ebb40e5babe35aea7"></a>

### `encryption_options (read: aspose.zip.saving.EncryptionSettings; write: aspose.zip.saving.EncryptionSettings)`

#### Remarks

Do not use this options for regular composition of encrypted archive, use [aspose.zip.saving.ArchiveEntrySettings.encryption\_settings](/zip/python-net/aspose.zip.saving/archiveentrysettings/#member-encryption_settings-9521d797e305ebfe97c5) instead.

 

Not compatible with [aspose.zip.saving.ArchiveSaveOptions.data\_descriptor\_policy](/zip/python-net/aspose.zip.saving/archivesaveoptions/#member-data_descriptor_policy-63156cf42b2a3831922f) having value [aspose.zip.saving.ZipDataDescriptorPolicy.FOR\_ALL\_FILE\_ENTRIES](/zip/python-net/aspose.zip.saving/zipdatadescriptorpolicy/#member-FOR_ALL_FILE_ENTRIES)

<a id="member-parallel_options"></a><a id="member-parallel_options-d68094df53d85c46bb59"></a>

### `parallel_options (read: aspose.zip.saving.ParallelOptions; write: aspose.zip.saving.ParallelOptions)`

#### Remarks

Assign it if you want to utilize several CPU cores while compressing several archive entries.

<a id="member-self_extractor_options"></a><a id="member-self_extractor_options-8ab012ed838831248829"></a>

### `self_extractor_options (read: aspose.zip.saving.SelfExtractorOptions; write: aspose.zip.saving.SelfExtractorOptions)`

#### Remarks

Assign it if you need to compose executable program to extract an archive without any software installed on the target computer.

### See Also

* namespace [aspose.zip.saving](/zip/python-net/aspose.zip.saving/)
* assembly [Aspose.Zip](/zip/python-net/)

