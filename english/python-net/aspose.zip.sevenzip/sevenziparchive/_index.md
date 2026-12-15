---
title: SevenZipArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.sevenzip/sevenziparchive/
---

## SevenZipArchive class

This class represents 7z archive file. Use it to compose and extract 7z archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-566350052d7266e5fd7b"></a>[`SevenZipArchive(new_entry_settings)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/__init__/#member-__init__-566350052d7266e5fd7b)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class with optional settings for its entries.|
|<a id="member-__init__-37ca0489c330b481549b"></a>[`SevenZipArchive(source_stream, options)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/__init__/#member-__init__-37ca0489c330b481549b)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-6701406713533bb3c06a"></a>[`SevenZipArchive(source_stream, password)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/__init__/#member-__init__-6701406713533bb3c06a)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-8b738a5bff5ecfeb7075"></a>[`SevenZipArchive(path, options)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/__init__/#member-__init__-8b738a5bff5ecfeb7075)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-b84a727a994dfe163834"></a>[`SevenZipArchive(path, password)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/__init__/#member-__init__-b84a727a994dfe163834)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-a3bbc8492999d5029d87"></a>[`SevenZipArchive(parts, password)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/__init__/#member-__init__-a3bbc8492999d5029d87)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class from multi-volume 7z archive and composes an entry list can be extracted from the archive.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-cbbac2b0f01eda443b4e"></a>[`entries`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/entries/)|Gets entries of [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>[`file_entries`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/file_entries/)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>[`format`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/format/)|Gets the archive format.|
|<a id="member-new_entry_settings"></a><a id="member-new_entry_settings-399824deb19af82c9aff"></a>[`new_entry_settings`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/new_entry_settings/)|Compression and encryption settings used for newly added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) items.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__enter__"></a><a id="member-__enter__-df6bd77dd162008d5ab1"></a>[`__enter__()`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/__enter__/)|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>[`__exit__(exc_type, exc, tb)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/__exit__/)|Exits the context.|
|<a id="member-create_entries"></a><a id="member-create_entries-421d7865f292ccd7821a"></a>[`create_entries(source_directory, include_root_directory)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/create_entries/)|Adds to the archive all files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-401ead9294baca6358cd"></a>[`create_entry(name, stream_provider, new_entry_settings)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/create_entry/#member-create_entry-401ead9294baca6358cd)|Create a single entry within the archive.|
|<a id="member-create_entry-92cb843c027adce9ca1b"></a>[`create_entry(name, source, new_entry_settings)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/create_entry/#member-create_entry-92cb843c027adce9ca1b)|Create a single entry within the archive.|
|<a id="member-create_entry-be553c023dd1ad33bddf"></a>[`create_entry(name, source, new_entry_settings, file_info)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/create_entry/#member-create_entry-be553c023dd1ad33bddf)|Create a single entry within the archive.|
|<a id="member-create_entry-49c1af2bfce529b882de"></a>[`create_entry(name, path, open_immediately, new_entry_settings)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/create_entry/#member-create_entry-49c1af2bfce529b882de)|Create a single entry within the archive.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-1c74f84d04012752393d"></a>[`extract_to_directory(destination_directory)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/extract_to_directory/#member-extract_to_directory-1c74f84d04012752393d)|Extracts all the files in the archive to the directory provided.|
|<a id="member-extract_to_directory-10485c7a6e2bb0aff32b"></a>[`extract_to_directory(destination_directory, password)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/extract_to_directory/#member-extract_to_directory-10485c7a6e2bb0aff32b)|Extracts all the files in the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-c51502cba5253e9309d8"></a>[`save(output, save_options)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/save/#member-save-c51502cba5253e9309d8)|Saves 7z archive to the stream provided.|
|<a id="member-save-15dc4d358eee698074c3"></a>[`save(destination_file_name, save_options)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/save/#member-save-15dc4d358eee698074c3)|Saves archive to a destination file provided.|
|<a id="member-save_split"></a><a id="member-save_split-538896ebcfc31acad97e"></a>[`save_split(arg0, arg1)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/save_split/)|Saves multi-volume archive to destination directory provided.|

### See Also

* namespace [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* assembly [Aspose.Zip](/zip/python-net/)

