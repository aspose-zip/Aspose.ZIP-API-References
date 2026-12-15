---
title: XzArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.xz/xzarchive/
---

## XzArchive class

This class represents xz archive file. Use it to compose and extract xz archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The XzArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-b1b618434a3687609774"></a>`XzArchive(settings: aspose.zip.xz.settings.XzArchiveSettings \| None = None, /) -> None`|Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class and composes the archive in xz format.|
|<a id="member-__init__-9bba4847d4f0a7b1e14e"></a>`XzArchive(source: typing.BinaryIO, options: aspose.zip.xz.settings.XzLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class prepared for decompressing.|
|<a id="member-__init__-d3d42b6cdc110754f0bd"></a>`XzArchive(path: str \| os.PathLike[str], options: aspose.zip.xz.settings.XzLoadOptions \| None = None, /) -> None`|Initializes a new instance of the [XzArchive](/zip/python-net/aspose.zip.xz/xzarchive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry.|
|<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>`uncompressed_size (read: int)`|Uncompressed size of the file data in bytes.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>`extract(destination: typing.BinaryIO, /) -> None`|Extracts xz archive to a stream.|
|<a id="member-extract-4408f462fcbd2927374e"></a>`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`|Extracts xz archive to a file by path.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts content of the archive to the directory provided.|
|<a id="member-save"></a><a id="member-save-63cc3953d29401b0f760"></a>`save(output: typing.BinaryIO, /) -> None`|Saves xz archive to the stream provided.|
|<a id="member-save-7a87642dedb88999c864"></a>`save(destination_file_name: str \| os.PathLike[str], /) -> None`|Saves xz archive to the destination file provided.|
|<a id="member-set_source"></a><a id="member-set_source-1820724610f8e597102b"></a>`set_source(source: typing.BinaryIO, /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-set_source-d1995d017600f603bb70"></a>`set_source(source_path: str \| os.PathLike[str], /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-c280a3225ce8c28160c2"></a>`__enter__() -> aspose.zip.xz.XzArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.xz](/zip/python-net/aspose.zip.xz/)
* assembly [Aspose.Zip](/zip/python-net/)

