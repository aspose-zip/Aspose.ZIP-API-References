---
title: Archive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip/archive/
---

## Archive class

This class represents a zip archive file. Use it to compose, extract, or update zip archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-5c93b72277d3b726b3f3"></a>[`Archive(new_entry_settings)`](/zip/python-net/aspose.zip/archive/__init__/#member-__init__-5c93b72277d3b726b3f3)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class with optional settings for its entries.|
|<a id="member-__init__-50294b53b7ab6d729ebd"></a>[`Archive(source_stream, load_options, new_entry_settings)`](/zip/python-net/aspose.zip/archive/__init__/#member-__init__-50294b53b7ab6d729ebd)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-1cbf83f20f761e4f8625"></a>[`Archive(path, load_options, new_entry_settings)`](/zip/python-net/aspose.zip/archive/__init__/#member-__init__-1cbf83f20f761e4f8625)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-a2a702024740145aea5e"></a>[`Archive(main_segment, segments_in_order, load_options)`](/zip/python-net/aspose.zip/archive/__init__/#member-__init__-a2a702024740145aea5e)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class from multi-volume ZIP archive and composes an entry list can be extracted from the archive.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-comment"></a><a id="member-comment-1a320b65fe4acafac230"></a>[`comment`](/zip/python-net/aspose.zip/archive/comment/)|Gets comment for the whole archive.|
|<a id="member-entries"></a><a id="member-entries-e2c7e0826ab76278f0db"></a>[`entries`](/zip/python-net/aspose.zip/archive/entries/)|Gets entries of [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>[`file_entries`](/zip/python-net/aspose.zip/archive/file_entries/)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>[`format`](/zip/python-net/aspose.zip/archive/format/)|Gets the archive format.|
|<a id="member-new_entry_settings"></a><a id="member-new_entry_settings-17f7601947935d5a818a"></a>[`new_entry_settings`](/zip/python-net/aspose.zip/archive/new_entry_settings/)|Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__enter__"></a><a id="member-__enter__-779a9bc6c3edb418c0bd"></a>[`__enter__()`](/zip/python-net/aspose.zip/archive/__enter__/)|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>[`__exit__(exc_type, exc, tb)`](/zip/python-net/aspose.zip/archive/__exit__/)|Exits the context.|
|<a id="member-create_entries"></a><a id="member-create_entries-717274498de2cf1b2563"></a>[`create_entries(source_directory, include_root_directory)`](/zip/python-net/aspose.zip/archive/create_entries/)|Add to the archive all files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-7e9b16ebc25d3f1ea679"></a>[`create_entry(name, stream_provider, new_entry_settings)`](/zip/python-net/aspose.zip/archive/create_entry/#member-create_entry-7e9b16ebc25d3f1ea679)|Create a single entry within the archive.|
|<a id="member-create_entry-ee405e809ad41f92ca65"></a>[`create_entry(name, source, new_entry_settings)`](/zip/python-net/aspose.zip/archive/create_entry/#member-create_entry-ee405e809ad41f92ca65)|Create a single entry within the archive.|
|<a id="member-create_entry-1cd8db650281bef6b534"></a>[`create_entry(name, source, new_entry_settings, file_info)`](/zip/python-net/aspose.zip/archive/create_entry/#member-create_entry-1cd8db650281bef6b534)|Create a single entry within the archive.|
|<a id="member-create_entry-e620fd70f02306a62975"></a>[`create_entry(name, path, open_immediately, new_entry_settings)`](/zip/python-net/aspose.zip/archive/create_entry/#member-create_entry-e620fd70f02306a62975)|Create a single entry within the archive.|
|<a id="member-delete_entry"></a><a id="member-delete_entry-a5e9c05f229f5973ba43"></a>[`delete_entry(entry)`](/zip/python-net/aspose.zip/archive/delete_entry/#member-delete_entry-a5e9c05f229f5973ba43)|Removes the first occurrence of the specific entry from the entry list.|
|<a id="member-delete_entry-e273ce0cfb58c81d49e9"></a>[`delete_entry(entry_index)`](/zip/python-net/aspose.zip/archive/delete_entry/#member-delete_entry-e273ce0cfb58c81d49e9)|Removes the entry from the entry list by index.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>[`extract_to_directory(arg0)`](/zip/python-net/aspose.zip/archive/extract_to_directory/)|Extracts all the files in the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-1170530ba73b64e8180c"></a>[`save(output_stream, save_options)`](/zip/python-net/aspose.zip/archive/save/#member-save-1170530ba73b64e8180c)|Saves archive to the stream provided.|
|<a id="member-save-88ad8a4295b1c97d67ca"></a>[`save(destination_file_name, save_options)`](/zip/python-net/aspose.zip/archive/save/#member-save-88ad8a4295b1c97d67ca)|Saves archive to the destination file provided.|
|<a id="member-save_split"></a><a id="member-save_split-f4abcf134a4cdda3152a"></a>[`save_split(volume_stream_provider, options)`](/zip/python-net/aspose.zip/archive/save_split/#member-save_split-f4abcf134a4cdda3152a)|Saves a multi-volume archive to streams supplied by a volume provider.|
|<a id="member-save_split-aff1f846e373c43ab082"></a>[`save_split(destination_directory, options)`](/zip/python-net/aspose.zip/archive/save_split/#member-save_split-aff1f846e373c43ab082)|Saves multi-volume archive to destination directory provided.|

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

