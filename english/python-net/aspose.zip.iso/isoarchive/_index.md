---
title: IsoArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.iso/isoarchive/
---

## IsoArchive class

Represents an ISO archive (ISO 9660).

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The IsoArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-e9247fd4d80e26e6102c"></a>`IsoArchive() -> None`|Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and creates an empty ISO archive for adding new files and directories.|
|<a id="member-__init__-b2fca3499242ce9608f9"></a>`IsoArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.iso.IsoLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and composes an entry list that can be extracted from the archive.|
|<a id="member-__init__-7c9f50f954966160565e"></a>`IsoArchive(path: str \| os.PathLike[str], load_options: aspose.zip.iso.IsoLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [IsoArchive](/zip/python-net/aspose.zip.iso/isoarchive/) class and composes an entry list that can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-00d44445401fb6d066cb"></a>`entries (read: typing.Sequence[aspose.zip.iso.IsoEntry])`|Gets entries of [IsoEntry](/zip/python-net/aspose.zip.iso/isoentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-create_directory"></a><a id="member-create_directory-7dbaf29fc63f3cbad51f"></a>`create_directory(arg0: str) -> aspose.zip.iso.IsoEntry`|Adds a directory to the ISO image.|
|<a id="member-create_entry"></a><a id="member-create_entry-62841a14f9e1d876be8a"></a>`create_entry(name: str \| os.PathLike[str], /) -> aspose.zip.iso.IsoEntry`|Adds a file to the ISO image.|
|<a id="member-create_entry-b329c59a2ae20f1081bd"></a>`create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.iso.IsoEntry`|Adds a file to the ISO image.|
|<a id="member-create_entry-519d49148c9e36eb3ab8"></a>`create_entry(name: str, file_path: str \| os.PathLike[str], /) -> aspose.zip.iso.IsoEntry`|Adds a file to the ISO image.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all entries to the specified directory.|
|<a id="member-save"></a><a id="member-save-7bbfd0e08ffa5f8010a3"></a>`save(stream: typing.BinaryIO, save_options: aspose.zip.iso.IsoSaveOptions \| None = None, /) -> None`|Saves the ISO image to the specified stream.|
|<a id="member-save-b5c2d7de78e1b910c734"></a>`save(path: str \| os.PathLike[str], save_options: aspose.zip.iso.IsoSaveOptions \| None = None, /) -> None`|Saves the ISO image to the specified path.|
|<a id="member-__enter__"></a><a id="member-__enter__-56c2659e5bcb817abfd0"></a>`__enter__() -> aspose.zip.iso.IsoArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.iso](/zip/python-net/aspose.zip.iso/)
* assembly [Aspose.Zip](/zip/python-net/)

