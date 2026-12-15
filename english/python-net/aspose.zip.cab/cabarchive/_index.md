---
title: CabArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.cab/cabarchive/
---

## CabArchive class

This class represents a CAB archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-28f2a0ee80a34c685e38"></a>[`CabArchive(settings)`](/zip/python-net/aspose.zip.cab/cabarchive/__init__/#member-__init__-28f2a0ee80a34c685e38)|Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class prepared for compressing.|
|<a id="member-__init__-920529ab23242bdfbd22"></a>[`CabArchive(source_stream, load_options)`](/zip/python-net/aspose.zip.cab/cabarchive/__init__/#member-__init__-920529ab23242bdfbd22)|Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-b7f258651e91cecfd1ad"></a>[`CabArchive(path, load_options)`](/zip/python-net/aspose.zip.cab/cabarchive/__init__/#member-__init__-b7f258651e91cecfd1ad)|Initializes a new instance of the [CabArchive](/zip/python-net/aspose.zip.cab/cabarchive/) class and composes an entry list can be extracted from the archive.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-b85432512ab7c6d416cf"></a>[`entries`](/zip/python-net/aspose.zip.cab/cabarchive/entries/)|Gets entries of [CabEntry](/zip/python-net/aspose.zip.cab/cabentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>[`file_entries`](/zip/python-net/aspose.zip.cab/cabarchive/file_entries/)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>[`format`](/zip/python-net/aspose.zip.cab/cabarchive/format/)|Gets the archive format.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__enter__"></a><a id="member-__enter__-cf06f1d7ad8e39059421"></a>[`__enter__()`](/zip/python-net/aspose.zip.cab/cabarchive/__enter__/)|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>[`__exit__(exc_type, exc, tb)`](/zip/python-net/aspose.zip.cab/cabarchive/__exit__/)|Exits the context.|
|<a id="member-create_entries"></a><a id="member-create_entries-8abdf77f3bc2a2a56c18"></a>[`create_entries(source_directory, include_root_directory)`](/zip/python-net/aspose.zip.cab/cabarchive/create_entries/)|Adds to the archive all files recursively from the specified directory path.|
|<a id="member-create_entry"></a><a id="member-create_entry-7069280cff33e75c59c6"></a>[`create_entry(name, stream_provider, new_entry_settings)`](/zip/python-net/aspose.zip.cab/cabarchive/create_entry/#member-create_entry-7069280cff33e75c59c6)|Create a single entry within the archive.|
|<a id="member-create_entry-ffac14ad677cfb0801ca"></a>[`create_entry(name, source, new_entry_settings)`](/zip/python-net/aspose.zip.cab/cabarchive/create_entry/#member-create_entry-ffac14ad677cfb0801ca)|Create a single entry within the archive.|
|<a id="member-create_entry-71e2deeefd8c7ece019f"></a>[`create_entry(name, path, new_entry_settings)`](/zip/python-net/aspose.zip.cab/cabarchive/create_entry/#member-create_entry-71e2deeefd8c7ece019f)|Create a single entry within the archive.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>[`extract_to_directory(arg0)`](/zip/python-net/aspose.zip.cab/cabarchive/extract_to_directory/)|Extracts all the files in the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-ace7095c49979ee45ec5"></a>[`save(output_stream, save_options)`](/zip/python-net/aspose.zip.cab/cabarchive/save/#member-save-ace7095c49979ee45ec5)|Saves archive to the stream provided.|
|<a id="member-save-241644d886f2d32cd2d1"></a>[`save(destination_file_name, save_options)`](/zip/python-net/aspose.zip.cab/cabarchive/save/#member-save-241644d886f2d32cd2d1)|Saves archive to the destination file provided.|
|<a id="member-save_split"></a><a id="member-save_split-3198890c72ea7c95fb46"></a>[`save_split(arg0, arg1)`](/zip/python-net/aspose.zip.cab/cabarchive/save_split/)|Saves the archive as a linked set of CAB volumes in the destination directory.|

### See Also

* namespace [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* assembly [Aspose.Zip](/zip/python-net/)

