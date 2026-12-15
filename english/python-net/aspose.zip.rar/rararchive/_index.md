---
title: RarArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.rar/rararchive/
---

## RarArchive class

This class represents RAR archive file. Use it to extract RAR archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The RarArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-583bf3302686df73d7dd"></a>`RarArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.rar.RarArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-62c344e30d2a74a08075"></a>`RarArchive(path: str \| os.PathLike[str], load_options: aspose.zip.rar.RarArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-e4bc74156e924d8b5bf6"></a>`entries (read: typing.Sequence[aspose.zip.rar.RarArchiveEntry])`|Gets entries of [RarArchiveEntry](/zip/python-net/aspose.zip.rar/rararchiveentry/) type constituting the rar archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-1c74f84d04012752393d"></a>`extract_to_directory(destination_directory: str \| os.PathLike[str], /) -> None`|Extracts all the files in the archive to the directory provided.|
|<a id="member-extract_to_directory-10485c7a6e2bb0aff32b"></a>`extract_to_directory(destination_directory: str \| os.PathLike[str], password: str \| None = None, /) -> None`|Extracts all the files in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-c205c5c59fd73eb7b287"></a>`__enter__() -> aspose.zip.rar.RarArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.rar](/zip/python-net/aspose.zip.rar/)
* assembly [Aspose.Zip](/zip/python-net/)

