---
title: GzipArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.gzip/gziparchive/
---

## GzipArchive class

This class represents a gzip archive file. Use it to compose or extract gzip archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The GzipArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-904e78e646381a39e915"></a>`GzipArchive() -> None`|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for compressing.|
|<a id="member-__init__-abc142f2cf590bbbdade"></a>`GzipArchive(source_stream: typing.BinaryIO, options: aspose.zip.gzip.GzipLoadOptions, /) -> None`|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.|
|<a id="member-__init__-2dde23cd733dbe21533a"></a>`GzipArchive(source_stream: typing.BinaryIO, parse_header: bool = False, /) -> None`|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.|
|<a id="member-__init__-ba42df61c65028e25d8a"></a>`GzipArchive(path: str \| os.PathLike[str], options: aspose.zip.gzip.GzipLoadOptions, /) -> None`|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.|
|<a id="member-__init__-5526c7c4d2eaf566f2b0"></a>`GzipArchive(path: str \| os.PathLike[str], parse_header: bool = False, /) -> None`|Initializes a new instance of the [GzipArchive](/zip/python-net/aspose.zip.gzip/gziparchive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry.|
|<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>`uncompressed_size (read: int)`|Gets size of an original file.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>`extract(destination: typing.BinaryIO, /) -> None`|Extracts the archive to the stream provided.|
|<a id="member-extract-4408f462fcbd2927374e"></a>`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`|Extracts the archive to the file by path.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts content of the archive to the directory provided.|
|<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>`open() -> typing.BinaryIO`|Opens the archive for extraction and provides a stream with archive content.|
|<a id="member-save"></a><a id="member-save-0ba7a225088637859f5a"></a>`save(output_stream: typing.BinaryIO, /) -> None`|Saves archive to the stream provided.|
|<a id="member-save-7a87642dedb88999c864"></a>`save(destination_file_name: str \| os.PathLike[str], /) -> None`|Saves archive to the destination file provided.|
|<a id="member-set_source"></a><a id="member-set_source-c09bcbec730431122507"></a>`set_source(tar_archive: aspose.zip.tar.TarArchive, /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-set_source-1820724610f8e597102b"></a>`set_source(source: typing.BinaryIO, /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-set_source-37834c71ad3448bd12a2"></a>`set_source(path: str \| os.PathLike[str], /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-8b58c2d73bd2250a44d1"></a>`__enter__() -> aspose.zip.gzip.GzipArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### Remarks

Gzip compression algorithm is based on the DEFLATE algorithm, which is a combination of LZ77 and Huffman coding.

### See Also

* namespace [aspose.zip.gzip](/zip/python-net/aspose.zip.gzip/)
* assembly [Aspose.Zip](/zip/python-net/)

