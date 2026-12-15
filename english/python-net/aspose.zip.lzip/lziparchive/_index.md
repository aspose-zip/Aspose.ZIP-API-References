---
title: LzipArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.lzip/lziparchive/
---

## LzipArchive class

This class represents a Lzip archive file. Use it to compose or extract Lzip archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The LzipArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-1a22e7ec7bd3371995e3"></a>`LzipArchive(settings: aspose.zip.lzip.LzipArchiveSettings \| None = None, /) -> None`|Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/).|
|<a id="member-__init__-a8bafebbfaba357706fc"></a>`LzipArchive(source_stream: typing.BinaryIO, options: aspose.zip.lzip.LzipLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/) class prepared for decompressing.|
|<a id="member-__init__-0846936e29de1ab447fd"></a>`LzipArchive(path: str \| os.PathLike[str], options: aspose.zip.lzip.LzipLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [LzipArchive](/zip/python-net/aspose.zip.lzip/lziparchive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry.|
|<a id="member-settings"></a><a id="member-settings-2a05f292594c69efcee1"></a>`settings (read: aspose.zip.lzip.LzipArchiveSettings)`|Gets the setting of particular lzip archive.|
|<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>`uncompressed_size (read: int)`|Uncompressed size of the file data in bytes.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract"></a><a id="member-extract-4408f462fcbd2927374e"></a>`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`|Extracts the entry to the filesystem by the path provided.|
|<a id="member-extract-c3b66a25d8420f078968"></a>`extract(destination: typing.BinaryIO, /) -> None`|Extracts lzip archive to a stream.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts content of the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-0ba7a225088637859f5a"></a>`save(output_stream: typing.BinaryIO, /) -> None`|Saves lzip archive to the stream provided.|
|<a id="member-save-7a87642dedb88999c864"></a>`save(destination_file_name: str \| os.PathLike[str], /) -> None`|Saves lzip archive to destination file provided.|
|<a id="member-set_source"></a><a id="member-set_source-1820724610f8e597102b"></a>`set_source(source: typing.BinaryIO, /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-set_source-37834c71ad3448bd12a2"></a>`set_source(path: str \| os.PathLike[str], /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-b0477a1d7c92688a0447"></a>`__enter__() -> aspose.zip.lzip.LzipArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.lzip](/zip/python-net/aspose.zip.lzip/)
* assembly [Aspose.Zip](/zip/python-net/)

