---
title: AppleArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.apple/applearchive/
---

## AppleArchive class

This class represents an Apple Archive (.aar) file. Use it to compose Apple Archive files.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-b7f5c4e767a4ed8f053d"></a>[`AppleArchive(new_entry_settings)`](/zip/python-net/aspose.zip.apple/applearchive/__init__/#member-__init__-b7f5c4e767a4ed8f053d)|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class with settings used for composed entries.|
|<a id="member-__init__-2c3eeebeae0fd8c5b941"></a>[`AppleArchive(source_stream, load_options)`](/zip/python-net/aspose.zip.apple/applearchive/__init__/#member-__init__-2c3eeebeae0fd8c5b941)|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-dec1eae2383fd0ca6267"></a>[`AppleArchive(path, load_options)`](/zip/python-net/aspose.zip.apple/applearchive/__init__/#member-__init__-dec1eae2383fd0ca6267)|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class and composes an entry list can be extracted from the archive.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-e33fc0455fc72de22449"></a>[`entries`](/zip/python-net/aspose.zip.apple/applearchive/entries/)|Gets entries constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>[`file_entries`](/zip/python-net/aspose.zip.apple/applearchive/file_entries/)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>[`format`](/zip/python-net/aspose.zip.apple/applearchive/format/)|Gets the archive format.|
|<a id="member-is_solid"></a><a id="member-is_solid-e5c510fee899bfa7cc3f"></a>[`is_solid`](/zip/python-net/aspose.zip.apple/applearchive/is_solid/)|Gets a value indicating whether the archive uses solid compression. In solid mode, all entry data is compressed as a single stream and individual entry extraction is not available. Use [aspose.zip.IArchive.extract\_to\_directory](/zip/python-net/aspose.zip/iarchive/extract_to_directory/#member-extract_to_directory-1c74f84d04012752393d) instead.|
|<a id="member-new_entry_settings"></a><a id="member-new_entry_settings-5b66b2c5af0a8a681705"></a>[`new_entry_settings`](/zip/python-net/aspose.zip.apple/applearchive/new_entry_settings/)|Gets settings used for newly composed entries.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__enter__"></a><a id="member-__enter__-a5a13ac744ca6e8d2d92"></a>[`__enter__()`](/zip/python-net/aspose.zip.apple/applearchive/__enter__/)|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>[`__exit__(exc_type, exc, tb)`](/zip/python-net/aspose.zip.apple/applearchive/__exit__/)|Exits the context.|
|<a id="member-create_entries"></a><a id="member-create_entries-ad08895d9b6ecbcea683"></a>[`create_entries(directory, include_root_directory)`](/zip/python-net/aspose.zip.apple/applearchive/create_entries/)|Adds to the archive all files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-275c2a8235ffcd276f54"></a>[`create_entry(name, source)`](/zip/python-net/aspose.zip.apple/applearchive/create_entry/#member-create_entry-275c2a8235ffcd276f54)|Creates a single entry within the archive.|
|<a id="member-create_entry-957f20e96be8549cf6dc"></a>[`create_entry(name, path, open_immediately)`](/zip/python-net/aspose.zip.apple/applearchive/create_entry/#member-create_entry-957f20e96be8549cf6dc)|Creates a single entry within the archive.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-1c74f84d04012752393d"></a>[`extract_to_directory(destination_directory)`](/zip/python-net/aspose.zip.apple/applearchive/extract_to_directory/)|Extracts all the files in the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-63cc3953d29401b0f760"></a>[`save(output)`](/zip/python-net/aspose.zip.apple/applearchive/save/#member-save-63cc3953d29401b0f760)|Saves archive to the stream provided.|
|<a id="member-save-7a87642dedb88999c864"></a>[`save(destination_file_name)`](/zip/python-net/aspose.zip.apple/applearchive/save/#member-save-7a87642dedb88999c864)|Saves archive to a destination file provided.|

### Remarks

Apple and Apple Archive are trademarks of Apple Inc.

### See Also

* namespace [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* assembly [Aspose.Zip](/zip/python-net/)

