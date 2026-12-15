---
title: IArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.zip/iarchive/
---

## IArchive class

This interface represents an archive.

The IArchive type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-1c74f84d04012752393d"></a>`extract_to_directory(destination_directory: str \| os.PathLike[str], /) -> None`|Extracts all the files in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-df93e3c3ef1fc131b522"></a>`__enter__() -> aspose.zip.IArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

