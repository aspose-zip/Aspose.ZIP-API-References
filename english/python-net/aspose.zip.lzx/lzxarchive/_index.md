---
title: LzxArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lzx/lzxarchive/
---

## LzxArchive class

This class represents a LZX (.lzx) archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The LzxArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-2ef3ea6b295f3088f333"></a>`LzxArchive(extraction_source: typing.BinaryIO, load_options: aspose.zip.lzx.LzxLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [LzxArchive](/zip/python-net/aspose.zip.lzx/lzxarchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-94649cab529cbf4833f4"></a>`LzxArchive(path: str \| os.PathLike[str], load_options: aspose.zip.lzx.LzxLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [LzxArchive](/zip/python-net/aspose.zip.lzx/lzxarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-7f0581c01942905bbfde"></a>`entries (read: typing.Sequence[aspose.zip.lzx.LzxArchiveEntry])`|Gets file entries of [LzxArchiveEntry](/zip/python-net/aspose.zip.lzx/lzxarchiveentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all the files and directories in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-5f6c659802d90b4834cc"></a>`__enter__() -> aspose.zip.lzx.LzxArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.lzx](/zip/python-net/aspose.zip.lzx/)
* assembly [Aspose.Zip](/zip/python-net/)

