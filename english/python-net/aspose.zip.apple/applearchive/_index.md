---
title: AppleArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.apple/applearchive/
---

## AppleArchive class

This class represents an Apple Archive (.aar) file. Use it to compose Apple Archive files.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The AppleArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-b7f5c4e767a4ed8f053d"></a>`AppleArchive(new_entry_settings: aspose.zip.apple.AppleArchiveEntrySettings \| None = None, /) -> None`|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class with settings used for composed entries.|
|<a id="member-__init__-2c3eeebeae0fd8c5b941"></a>`AppleArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.apple.AppleArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-dec1eae2383fd0ca6267"></a>`AppleArchive(path: str \| os.PathLike[str], load_options: aspose.zip.apple.AppleArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-e33fc0455fc72de22449"></a>`entries (read: typing.Sequence[aspose.zip.apple.AppleArchiveEntry])`|Gets entries constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-is_solid"></a><a id="member-is_solid-e5c510fee899bfa7cc3f"></a>`is_solid (read: bool)`|Gets a value indicating whether the archive uses solid compression. In solid mode, all entry data is compressed as a single stream and individual entry extraction is not available. Use [aspose.zip.IArchive.extract\_to\_directory](/zip/python-net/aspose.zip/iarchive/#member-extract_to_directory-1c74f84d04012752393d) instead.|
|<a id="member-new_entry_settings"></a><a id="member-new_entry_settings-5b66b2c5af0a8a681705"></a>`new_entry_settings (read: aspose.zip.apple.AppleArchiveEntrySettings)`|Gets settings used for newly composed entries.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-create_entries"></a><a id="member-create_entries-ad08895d9b6ecbcea683"></a>`create_entries(directory: str \| os.PathLike[str], include_root_directory: bool = True) -> aspose.zip.apple.AppleArchive`|Adds to the archive all files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-275c2a8235ffcd276f54"></a>`create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.apple.AppleArchiveEntry`|Creates a single entry within the archive.|
|<a id="member-create_entry-957f20e96be8549cf6dc"></a>`create_entry(name: str, path: str \| os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.apple.AppleArchiveEntry`|Creates a single entry within the archive.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-1c74f84d04012752393d"></a>`extract_to_directory(destination_directory: str \| os.PathLike[str], /) -> None`|Extracts all the files in the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-63cc3953d29401b0f760"></a>`save(output: typing.BinaryIO, /) -> None`|Saves archive to the stream provided.|
|<a id="member-save-7a87642dedb88999c864"></a>`save(destination_file_name: str \| os.PathLike[str], /) -> None`|Saves archive to a destination file provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-a5a13ac744ca6e8d2d92"></a>`__enter__() -> aspose.zip.apple.AppleArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### Remarks

Apple and Apple Archive are trademarks of Apple Inc.

### See Also

* namespace [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* assembly [Aspose.Zip](/zip/python-net/)

