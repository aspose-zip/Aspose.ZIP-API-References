---
title: Archive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip/archive/
---

## Archive class

This class represents a zip archive file. Use it to compose, extract, or update zip archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The Archive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-5c93b72277d3b726b3f3"></a>`Archive(new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> None`|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class with optional settings for its entries.|
|<a id="member-__init__-50294b53b7ab6d729ebd"></a>`Archive(source_stream: typing.BinaryIO, load_options: aspose.zip.ArchiveLoadOptions \| None = None, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> None`|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-1cbf83f20f761e4f8625"></a>`Archive(path: str \| os.PathLike[str], load_options: aspose.zip.ArchiveLoadOptions \| None = None, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> None`|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-a2a702024740145aea5e"></a>`Archive(main_segment: str \| os.PathLike[str], segments_in_order: typing.Sequence[str], load_options: aspose.zip.ArchiveLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class from multi-volume ZIP archive and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-comment"></a><a id="member-comment-1a320b65fe4acafac230"></a>`comment (read: str)`|Gets comment for the whole archive.|
|<a id="member-entries"></a><a id="member-entries-e2c7e0826ab76278f0db"></a>`entries (read: typing.Sequence[aspose.zip.ArchiveEntry])`|Gets entries of [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-new_entry_settings"></a><a id="member-new_entry_settings-17f7601947935d5a818a"></a>`new_entry_settings (read: aspose.zip.saving.ArchiveEntrySettings)`|Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-create_entries"></a><a id="member-create_entries-717274498de2cf1b2563"></a>`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.Archive`|Add to the archive all files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-7e9b16ebc25d3f1ea679"></a>`create_entry(name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> aspose.zip.ArchiveEntry`|Create a single entry within the archive.|
|<a id="member-create_entry-ee405e809ad41f92ca65"></a>`create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> aspose.zip.ArchiveEntry`|Create a single entry within the archive.|
|<a id="member-create_entry-1cd8db650281bef6b534"></a>`create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings, file_info: str \| os.PathLike[str], /) -> aspose.zip.ArchiveEntry`|Create a single entry within the archive.|
|<a id="member-create_entry-e620fd70f02306a62975"></a>`create_entry(name: str, path: str \| os.PathLike[str], open_immediately: bool = False, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> aspose.zip.ArchiveEntry`|Create a single entry within the archive.|
|<a id="member-delete_entry"></a><a id="member-delete_entry-a5e9c05f229f5973ba43"></a>`delete_entry(entry: aspose.zip.ArchiveEntry, /) -> aspose.zip.Archive`|Removes the first occurrence of the specific entry from the entry list.|
|<a id="member-delete_entry-e273ce0cfb58c81d49e9"></a>`delete_entry(entry_index: int, /) -> aspose.zip.Archive`|Removes the entry from the entry list by index.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all the files in the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-1170530ba73b64e8180c"></a>`save(output_stream: typing.BinaryIO, save_options: aspose.zip.saving.ArchiveSaveOptions \| None = None, /) -> None`|Saves archive to the stream provided.|
|<a id="member-save-88ad8a4295b1c97d67ca"></a>`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.saving.ArchiveSaveOptions \| None = None, /) -> None`|Saves archive to the destination file provided.|
|<a id="member-save_split"></a><a id="member-save_split-f4abcf134a4cdda3152a"></a>`save_split(volume_stream_provider: aspose.zip.saving.IVolumeStreamProvider, options: aspose.zip.saving.SplitArchiveSaveOptions, /) -> None`|Saves a multi-volume archive to streams supplied by a volume provider.|
|<a id="member-save_split-aff1f846e373c43ab082"></a>`save_split(destination_directory: str \| os.PathLike[str], options: aspose.zip.saving.SplitArchiveSaveOptions, /) -> None`|Saves multi-volume archive to destination directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-779a9bc6c3edb418c0bd"></a>`__enter__() -> aspose.zip.Archive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

