---
title: ArchiveEntryEncrypted
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip/archiveentryencrypted/
---

## ArchiveEntryEncrypted class

Zip entry that needs to be compressed with encryption or decompressed with decryption.

**Inheritance:** [aspose.zip.ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/)

## Properties
| Name | Description |
| :- | :- |
|[`comment`](/zip/python-net/aspose.zip/archiveentry/comment/)|Gets comment of the entry within archive. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`compressed_size`](/zip/python-net/aspose.zip/archiveentry/compressed_size/)|Gets size of the compressed file. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`compression_settings`](/zip/python-net/aspose.zip/archiveentry/compression_settings/)|Gets settings for compression or decompression. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`data_source`](/zip/python-net/aspose.zip/archiveentry/data_source/)|Source for the entry if the entry was added to the archive, not extracted. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|<a id="member-encryption_settings"></a><a id="member-encryption_settings-9521d797e305ebfe97c5"></a>[`encryption_settings`](/zip/python-net/aspose.zip/archiveentryencrypted/encryption_settings/)|Gets settings for encryption or decryption.|
|[`is_directory`](/zip/python-net/aspose.zip/archiveentry/is_directory/)|Gets a value indicating whether the entry represents a directory. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`length`](/zip/python-net/aspose.zip/archiveentry/length/)|Gets the length of the entry in bytes. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`modification_time`](/zip/python-net/aspose.zip/archiveentry/modification_time/)|Gets or sets last modified date and time. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`name`](/zip/python-net/aspose.zip/archiveentry/name/)|Gets name of the entry within the archive. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`uncompressed_size`](/zip/python-net/aspose.zip/archiveentry/uncompressed_size/)|Gets size of the original file. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
## Methods
| Name | Description |
| :- | :- |
|[`__repr__()`](/zip/python-net/aspose.zip/archiveentry/__repr__/)|Returns a string representation of the object. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`extract(destination, password)`](/zip/python-net/aspose.zip/archiveentry/extract/#member-extract-a20fb18f6b82c2bbee5a)|Extracts the entry to the stream provided. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`extract(path, password)`](/zip/python-net/aspose.zip/archiveentry/extract/#member-extract-bddf154a91afd8821b0d)|Extracts the entry to the filesystem by the path provided. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`extract(destination)`](/zip/python-net/aspose.zip/archiveentry/extract/#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`extract(path)`](/zip/python-net/aspose.zip/archiveentry/extract/#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`open(password)`](/zip/python-net/aspose.zip/archiveentry/open/)|Opens the entry for extraction and provides a stream with decompressed entry content. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
## Events
| Name | Description |
| :- | :- |
|[`compression_progressed`](/zip/python-net/aspose.zip/archiveentry/compression_progressed/)|Raises when a portion of raw stream compressed. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|
|[`extraction_progressed`](/zip/python-net/aspose.zip/archiveentry/extraction_progressed/)|Raises when a portion of raw stream extracted. (Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/))|

### Remarks

Cast an [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance to [ArchiveEntryEncrypted](/zip/python-net/aspose.zip/archiveentryencrypted/) to determine whether the entry encrypted or not.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

