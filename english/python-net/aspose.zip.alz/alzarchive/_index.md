---
title: AlzArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.alz/alzarchive/
---

## AlzArchive class

This class represents an ALZ archive file. Use it to extract alz archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The AlzArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-953743e9a0950edcd568"></a>`AlzArchive(stream: typing.BinaryIO, load_options: aspose.zip.alz.AlzArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [AlzArchive](/zip/python-net/aspose.zip.alz/alzarchive/) class from a stream.|
|<a id="member-__init__-46a0958c16b693e881c6"></a>`AlzArchive(file_path: str \| os.PathLike[str], load_options: aspose.zip.alz.AlzArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [AlzArchive](/zip/python-net/aspose.zip.alz/alzarchive/) class from a file path.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-bdf3f0f6219d520fe409"></a>`entries (read: typing.Sequence[aspose.zip.alz.AlzEntry])`|Gets the list of files in the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all the files and directories in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-f1dd4d1d29aaffaabfdf"></a>`__enter__() -> aspose.zip.alz.AlzArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.alz](/zip/python-net/aspose.zip.alz/)
* assembly [Aspose.Zip](/zip/python-net/)

