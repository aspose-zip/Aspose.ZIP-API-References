---
title: XarArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip.xar/xararchive/
---

## XarArchive class

This class represents a xar archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The XarArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-4e5282ac323e8d4df551"></a>`XarArchive(default_compression_settings: aspose.zip.xar.XarCompressionSettings \| None = None, /) -> None`|Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class.|
|<a id="member-__init__-46f43679504565399269"></a>`XarArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.xar.XarLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-757c68f98cde12d26607"></a>`XarArchive(path: str \| os.PathLike[str], load_options: aspose.zip.xar.XarLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [XarArchive](/zip/python-net/aspose.zip.xar/xararchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-d67be1283e8535496885"></a>`entries (read: typing.Iterable[aspose.zip.xar.XarEntry])`|Gets entries of [XarEntry](/zip/python-net/aspose.zip.xar/xarentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-create_entries"></a><a id="member-create_entries-1fc2a55b4f454c8c142b"></a>`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, compression_settings: aspose.zip.xar.XarCompressionSettings \| None = None, /) -> aspose.zip.xar.XarArchive`|Adds to the archive all the files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-c5f5c332442defc9d55c"></a>`create_entry(name: str, source: typing.BinaryIO, compression_settings: aspose.zip.xar.XarCompressionSettings \| None = None, /) -> aspose.zip.xar.XarEntry`|Create a single entry within the archive.|
|<a id="member-create_entry-b190a859c8ab69686122"></a>`create_entry(name: str, source_path: str \| os.PathLike[str], open_immediately: bool = False, compression_settings: aspose.zip.xar.XarCompressionSettings \| None = None, /) -> aspose.zip.xar.XarEntry`|Create a single entry within the archive.|
|<a id="member-delete_entry"></a><a id="member-delete_entry-550fa83327d90694208d"></a>`delete_entry(arg0: aspose.zip.xar.XarEntry) -> aspose.zip.xar.XarArchive`|Removes the first occurrence of a specific entry from the entry list.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all the files in the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-27e4f1d36bdd63dcba12"></a>`save(output: typing.BinaryIO, save_options: aspose.zip.xar.XarSaveOptions \| None = None, /) -> None`|Saves archive to the stream provided.|
|<a id="member-save-a789542d468a17038173"></a>`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.xar.XarSaveOptions \| None = None, /) -> None`|Saves archive to the destination file provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-3af7122a085e1da4fb61"></a>`__enter__() -> aspose.zip.xar.XarArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.xar](/zip/python-net/aspose.zip.xar/)
* assembly [Aspose.Zip](/zip/python-net/)

