---
title: ZArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.z/zarchive/
---

## ZArchive class

This class represents a Z (compress) archive file. Use it to compose or extract Z archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-5a899fea3ac4400c2abf"></a>[`ZArchive()`](/zip/python-net/aspose.zip.z/zarchive/__init__/#member-__init__-5a899fea3ac4400c2abf)|Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for compressing.|
|<a id="member-__init__-50b3ca78c8b365618e0b"></a>[`ZArchive(source, load_options)`](/zip/python-net/aspose.zip.z/zarchive/__init__/#member-__init__-50b3ca78c8b365618e0b)|Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for decompressing.|
|<a id="member-__init__-df070e33b2fe98bad1eb"></a>[`ZArchive(path, load_options)`](/zip/python-net/aspose.zip.z/zarchive/__init__/#member-__init__-df070e33b2fe98bad1eb)|Initializes a new instance of the [ZArchive](/zip/python-net/aspose.zip.z/zarchive/) class prepared for decompressing.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>[`file_entries`](/zip/python-net/aspose.zip.z/zarchive/file_entries/)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>[`format`](/zip/python-net/aspose.zip.z/zarchive/format/)|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>[`length`](/zip/python-net/aspose.zip.z/zarchive/length/)|Gets the length of the entry in bytes.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>[`name`](/zip/python-net/aspose.zip.z/zarchive/name/)|Gets name of the entry.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__enter__"></a><a id="member-__enter__-392d219cc395df6bcd4a"></a>[`__enter__()`](/zip/python-net/aspose.zip.z/zarchive/__enter__/)|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>[`__exit__(exc_type, exc, tb)`](/zip/python-net/aspose.zip.z/zarchive/__exit__/)|Exits the context.|
|<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>[`extract(destination)`](/zip/python-net/aspose.zip.z/zarchive/extract/#member-extract-c3b66a25d8420f078968)|Extracts Z archive to a stream.|
|<a id="member-extract-4408f462fcbd2927374e"></a>[`extract(path)`](/zip/python-net/aspose.zip.z/zarchive/extract/#member-extract-4408f462fcbd2927374e)|Extracts Z archive to a file by path.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>[`extract_to_directory(arg0)`](/zip/python-net/aspose.zip.z/zarchive/extract_to_directory/)|Extracts content of the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-da77a7c9e40e00ca653b"></a>[`save(output, settings)`](/zip/python-net/aspose.zip.z/zarchive/save/#member-save-da77a7c9e40e00ca653b)|Saves xz archive to the stream provided.|
|<a id="member-save-44355e5776b4fcee8a05"></a>[`save(destination_file_name, settings)`](/zip/python-net/aspose.zip.z/zarchive/save/#member-save-44355e5776b4fcee8a05)|Saves Z archive to the destination file provided.|
|<a id="member-set_source"></a><a id="member-set_source-1820724610f8e597102b"></a>[`set_source(source)`](/zip/python-net/aspose.zip.z/zarchive/set_source/#member-set_source-1820724610f8e597102b)|Sets the content to be compressed within the archive.|
|<a id="member-set_source-d1995d017600f603bb70"></a>[`set_source(source_path)`](/zip/python-net/aspose.zip.z/zarchive/set_source/#member-set_source-d1995d017600f603bb70)|Sets the content to be compressed within the archive.|

### Remarks

See https://docs.fileformat.com/compression/z/

### See Also

* namespace [aspose.zip.z](/zip/python-net/aspose.zip.z/)
* assembly [Aspose.Zip](/zip/python-net/)

