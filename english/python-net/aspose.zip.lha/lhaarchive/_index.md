---
title: LhaArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lha/lhaarchive/
---

## LhaArchive class

This class represents a LHA (.lzh) archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The LhaArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-73e0460aa37cdfa20e7c"></a>`LhaArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.lha.LhaLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [LhaArchive](/zip/python-net/aspose.zip.lha/lhaarchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-251f404eda8e4fb683b6"></a>`LhaArchive(path: str \| os.PathLike[str], load_options: aspose.zip.lha.LhaLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [LhaArchive](/zip/python-net/aspose.zip.lha/lhaarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-be7abfef92b91751bf43"></a>`entries (read: typing.Sequence[aspose.zip.lha.LhaArchiveEntry])`|Gets file entries of [LhaArchiveEntry](/zip/python-net/aspose.zip.lha/lhaarchiveentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all the files and directories in the archive to the directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-4ed6be727de3e9767855"></a>`__enter__() -> aspose.zip.lha.LhaArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### Remarks

Only the following compression methods are supported: 

- Method: Explanation
- lh0: Uncompressed
- lh4: 8 KiB sliding dictionary and static Huffman
- lh5: 16 KiB sliding dictionary and static Huffman
- lh6: 64 KiB sliding dictionary and static Huffman
- lh7: 128 KiB sliding dictionary and static Huffman
- lhx: 1 Mib sliding dictionary and static Huffman
- lhd: Directory

### See Also

* namespace [aspose.zip.lha](/zip/python-net/aspose.zip.lha/)
* assembly [Aspose.Zip](/zip/python-net/)

