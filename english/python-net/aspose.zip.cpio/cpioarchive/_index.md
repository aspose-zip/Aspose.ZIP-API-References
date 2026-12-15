---
title: CpioArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.cpio/cpioarchive/
---

## CpioArchive class

This class represents cpio archive file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The CpioArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-7ba67d96d19c85004b50"></a>`CpioArchive() -> None`|Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class.|
|<a id="member-__init__-5f39ab9a30772f454bfc"></a>`CpioArchive(source_stream: typing.BinaryIO, /) -> None`|Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-41665c8b5ee7da206a00"></a>`CpioArchive(path: str \| os.PathLike[str], /) -> None`|Initializes a new instance of the [CpioArchive](/zip/python-net/aspose.zip.cpio/cpioarchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-97a9b1ce29621c0221cd"></a>`entries (read: typing.Sequence[aspose.zip.cpio.CpioEntry])`|Gets entries of [CpioEntry](/zip/python-net/aspose.zip.cpio/cpioentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-create_entries"></a><a id="member-create_entries-d87af8181f91aa40360b"></a>`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.cpio.CpioArchive`|Adds to the archive all the files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-911a0ce445885418e9c7"></a>`create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.cpio.CpioEntry`|Create a single entry within the archive.|
|<a id="member-create_entry-83779f23bc5e2ec9c51e"></a>`create_entry(name: str, source_path: str \| os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.cpio.CpioEntry`|Create a single entry within the archive.|
|<a id="member-delete_entry"></a><a id="member-delete_entry-4ae919b4dcc48861909c"></a>`delete_entry(entry: aspose.zip.cpio.CpioEntry, /) -> aspose.zip.cpio.CpioArchive`|Removes the first occurrence of a specific entry from the entry list.|
|<a id="member-delete_entry-2e2d02dd3baba2308cc7"></a>`delete_entry(entry_index: int, /) -> aspose.zip.cpio.CpioArchive`|Removes the entry from the entry list by index.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts all the files in the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-695920d384ce5e744f4e"></a>`save(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the stream provided.|
|<a id="member-save-e8406db0ee50cab88d6c"></a>`save(destination_file_name: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to a destination file provided.|
|<a id="member-save_gzipped"></a><a id="member-save_gzipped-07c7511adb9d34a1980d"></a>`save_gzipped(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the stream with gzip compression.|
|<a id="member-save_gzipped-114ee36d2bbde2975176"></a>`save_gzipped(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the file by path with gzip compression.|
|<a id="member-save_lzma_compressed"></a><a id="member-save_lzma_compressed-12dab75f9c9c53c3a963"></a>`save_lzma_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves the archive to the stream with LZMA compression.|
|<a id="member-save_lzma_compressed-1740a285cd62178f2c44"></a>`save_lzma_compressed(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves the archive to the file by path with lzma compression.|
|<a id="member-save_lzipped"></a><a id="member-save_lzipped-6403fc63c5d7fdc830ae"></a>`save_lzipped(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the stream with lzip compression.|
|<a id="member-save_lzipped-3ad71d41c04ea3a748a6"></a>`save_lzipped(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the file by path with lzip compression.|
|<a id="member-save_xz_compressed"></a><a id="member-save_xz_compressed-18d3798a6d49bcdd5b4a"></a>`save_xz_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, settings: aspose.zip.xz.settings.XzArchiveSettings \| None = None, /) -> None`|Saves archive to the stream with xz compression.|
|<a id="member-save_xz_compressed-817d422debe2b76f9edd"></a>`save_xz_compressed(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, settings: aspose.zip.xz.settings.XzArchiveSettings \| None = None, /) -> None`|Saves archive to the path by path with xz compression.|
|<a id="member-save_z_compressed"></a><a id="member-save_z_compressed-c70ac44d7ea4a5714532"></a>`save_z_compressed(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the stream with Z compression.|
|<a id="member-save_z_compressed-f4b32b331734ef2a0f14"></a>`save_z_compressed(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the path by path with Z compression.|
|<a id="member-save_zstandard"></a><a id="member-save_zstandard-eb06415ae18a07243a39"></a>`save_zstandard(output: typing.BinaryIO, cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the stream with Zstandard compression.|
|<a id="member-save_zstandard-62b7bf36d2f2e2025db2"></a>`save_zstandard(path: str \| os.PathLike[str], cpio_format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Saves archive to the file by path with Zstandard compression.|
|<a id="member-__enter__"></a><a id="member-__enter__-7682a414838e5165a324"></a>`__enter__() -> aspose.zip.cpio.CpioArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.cpio](/zip/python-net/aspose.zip.cpio/)
* assembly [Aspose.Zip](/zip/python-net/)

