---
title: ArchiveEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip/archiveentry/
---

## ArchiveEntry class

Represents single file within archive.

**Inheritance:** [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

## Properties
| Name | Description |
| :- | :- |
|<a id="member-comment"></a><a id="member-comment-1a320b65fe4acafac230"></a>[`comment`](/zip/python-net/aspose.zip/archiveentry/comment/)|Gets comment of the entry within archive.|
|<a id="member-compressed_size"></a><a id="member-compressed_size-bf6eec9aca3cc05df0ab"></a>[`compressed_size`](/zip/python-net/aspose.zip/archiveentry/compressed_size/)|Gets size of the compressed file.|
|<a id="member-compression_settings"></a><a id="member-compression_settings-13779efed32ffb4d74de"></a>[`compression_settings`](/zip/python-net/aspose.zip/archiveentry/compression_settings/)|Gets settings for compression or decompression.|
|<a id="member-data_source"></a><a id="member-data_source-6df6e20b714e1c714551"></a>[`data_source`](/zip/python-net/aspose.zip/archiveentry/data_source/)|Source for the entry if the entry was added to the archive, not extracted.|
|<a id="member-is_directory"></a><a id="member-is_directory-926d2d7b03c65cc88e2c"></a>[`is_directory`](/zip/python-net/aspose.zip/archiveentry/is_directory/)|Gets a value indicating whether the entry represents a directory.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>[`length`](/zip/python-net/aspose.zip/archiveentry/length/)|Gets the length of the entry in bytes.|
|<a id="member-modification_time"></a><a id="member-modification_time-a8373f362625e2af3896"></a>[`modification_time`](/zip/python-net/aspose.zip/archiveentry/modification_time/)|Gets or sets last modified date and time.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>[`name`](/zip/python-net/aspose.zip/archiveentry/name/)|Gets name of the entry within the archive.|
|<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>[`uncompressed_size`](/zip/python-net/aspose.zip/archiveentry/uncompressed_size/)|Gets size of the original file.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__repr__"></a><a id="member-__repr__-614fd5bd7cb9c982df40"></a>[`__repr__()`](/zip/python-net/aspose.zip/archiveentry/__repr__/)|Returns a string representation of the object.|
|<a id="member-extract"></a><a id="member-extract-a20fb18f6b82c2bbee5a"></a>[`extract(destination, password)`](/zip/python-net/aspose.zip/archiveentry/extract/#member-extract-a20fb18f6b82c2bbee5a)|Extracts the entry to the stream provided.|
|<a id="member-extract-bddf154a91afd8821b0d"></a>[`extract(path, password)`](/zip/python-net/aspose.zip/archiveentry/extract/#member-extract-bddf154a91afd8821b0d)|Extracts the entry to the filesystem by the path provided.|
|<a id="member-extract-c3b66a25d8420f078968"></a>[`extract(destination)`](/zip/python-net/aspose.zip/archiveentry/extract/#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|<a id="member-extract-4408f462fcbd2927374e"></a>[`extract(path)`](/zip/python-net/aspose.zip/archiveentry/extract/#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|<a id="member-open"></a><a id="member-open-6f3acd7e75507ebcbcc4"></a>[`open(password)`](/zip/python-net/aspose.zip/archiveentry/open/)|Opens the entry for extraction and provides a stream with decompressed entry content.|
## Events
| Name | Description |
| :- | :- |
|<a id="member-compression_progressed"></a><a id="member-compression_progressed-5d47e225cff8138f8470"></a>[`compression_progressed`](/zip/python-net/aspose.zip/archiveentry/compression_progressed/)|Raises when a portion of raw stream compressed.|
|<a id="member-extraction_progressed"></a><a id="member-extraction_progressed-72c4ec19e1f1a18e6e43"></a>[`extraction_progressed`](/zip/python-net/aspose.zip/archiveentry/extraction_progressed/)|Raises when a portion of raw stream extracted.|

### Remarks

Cast an [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance to [ArchiveEntryEncrypted](/zip/python-net/aspose.zip/archiveentryencrypted/) to determine whether the entry encrypted or not.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

