---
title: ArjArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.arj/arjarchive/
---

## ArjArchive class

This class represents an ARJ archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The ArjArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-3f800c2fe9f132c8d53b"></a>`ArjArchive(extraction_source: typing.BinaryIO, load_options: aspose.zip.arj.ArjLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [ArjArchive](/zip/python-net/aspose.zip.arj/arjarchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-eb4991c2f1f3b2603335"></a>`ArjArchive(path: str \| os.PathLike[str], load_options: aspose.zip.arj.ArjLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [ArjArchive](/zip/python-net/aspose.zip.arj/arjarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-commentary"></a><a id="member-commentary-f5999b7ed88bb8129a43"></a>`commentary (read: str)`|Gets the commentary.|
|<a id="member-entries"></a><a id="member-entries-3fd3b19125e91ff225a0"></a>`entries (read: typing.Sequence[aspose.zip.arj.ArjEntryPlain])`|Gets entries of [ArjEntryPlain](/zip/python-net/aspose.zip.arj/arjentryplain/) type constituting the ARJ archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets the original name.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all entries to the specified directory.|
|<a id="member-__enter__"></a><a id="member-__enter__-8333857616ff1995c91b"></a>`__enter__() -> aspose.zip.arj.ArjArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### Remarks

Only the following compression methods are supported: 

- Method: Explanation
- 0: Uncompressed
- 1: Combination of LZ77 and adaptive Huffman coding. Best ratio.
- 2: Combination of LZ77 and adaptive Huffman coding.
- 3: Combination of LZ77 and adaptive Huffman coding. Best speed.

### See Also

* namespace [aspose.zip.arj](/zip/python-net/aspose.zip.arj/)
* assembly [Aspose.Zip](/zip/python-net/)

