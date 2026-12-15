---
title: EggArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.egg/eggarchive/
---

## EggArchive class

This class represents an EGG archive file. Use it to extract EGG archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The EggArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-4b51137ee541c33f1143"></a>`EggArchive(stream: typing.BinaryIO, load_options: aspose.zip.egg.EggArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [EggArchive](/zip/python-net/aspose.zip.egg/eggarchive/) class from a stream.|
|<a id="member-__init__-1f8c12a3b23f6c4488b3"></a>`EggArchive(path: str \| os.PathLike[str], load_options: aspose.zip.egg.EggArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [EggArchive](/zip/python-net/aspose.zip.egg/eggarchive/) class from a file path.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-comment"></a><a id="member-comment-1a320b65fe4acafac230"></a>`comment (read: str)`|Gets comment for the whole archive.|
|<a id="member-entries"></a><a id="member-entries-baac678218bbcddc3480"></a>`entries (read: typing.Sequence[aspose.zip.egg.EggEntry])`|Gets the list of files in the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts the archived files to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-5a403022274407473557"></a>`__enter__() -> aspose.zip.egg.EggArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.egg](/zip/python-net/aspose.zip.egg/)
* assembly [Aspose.Zip](/zip/python-net/)

