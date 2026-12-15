---
title: Bzip2Archive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.bzip2/bzip2archive/
---

## Bzip2Archive class

This class represents bzip2 archive file. Use it to compose or extract bzip2 archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The Bzip2Archive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-a23e31762588d974e212"></a>`Bzip2Archive() -> None`|Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for compressing.|
|<a id="member-__init__-d4c83b7fefc9f05f3498"></a>`Bzip2Archive(source_stream: typing.BinaryIO, load_options: aspose.zip.bzip2.Bzip2LoadOptions \| None = None, /) -> None`|Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for decompressing.|
|<a id="member-__init__-8b95a8eb0c0581ddc3f5"></a>`Bzip2Archive(path: str \| os.PathLike[str], load_options: aspose.zip.bzip2.Bzip2LoadOptions \| None = None, /) -> None`|Initializes a new instance of the [Bzip2Archive](/zip/python-net/aspose.zip.bzip2/bzip2archive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>`extract(destination: typing.BinaryIO, /) -> None`|Extracts the archive to the stream provided.|
|<a id="member-extract-4408f462fcbd2927374e"></a>`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`|Extracts the archive to the file by path.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts content of the archive to the directory provided.|
|<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>`open() -> typing.BinaryIO`|Opens the archive for extraction and provides a stream with archive content.|
|<a id="member-save"></a><a id="member-save-adebc402a99736ed8ab1"></a>`save(output_stream: typing.BinaryIO, save_options: aspose.zip.bzip2.Bzip2SaveOptions \| None = None, /) -> None`|Saves archive to the stream provided.|
|<a id="member-save-328b1328fc19cbb3efbd"></a>`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.bzip2.Bzip2SaveOptions \| None = None, /) -> None`|Saves archive to a destination file provided.|
|<a id="member-set_source"></a><a id="member-set_source-461c321dcc898427ea86"></a>`set_source(cpio_archive: aspose.zip.cpio.CpioArchive, format: aspose.zip.cpio.CpioFormat = aspose.zip.cpio.CpioFormat.OLD_ASCII, /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-set_source-1d814dd30180879896e8"></a>`set_source(tar_archive: aspose.zip.tar.TarArchive, format: aspose.zip.tar.TarFormat = aspose.zip.tar.TarFormat.US_TAR, /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-set_source-1820724610f8e597102b"></a>`set_source(source: typing.BinaryIO, /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-set_source-37834c71ad3448bd12a2"></a>`set_source(path: str \| os.PathLike[str], /) -> None`|Sets the content to be compressed within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-bf3ce0a744787a8b7f28"></a>`__enter__() -> aspose.zip.bzip2.Bzip2Archive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### Remarks

bzip2 compresses files using the Burrows-Wheeler block sorting text compression algorithm, and Huffman coding. See more: https://en.wikipedia.org/wiki/Bzip2

### See Also

* namespace [aspose.zip.bzip2](/zip/python-net/aspose.zip.bzip2/)
* assembly [Aspose.Zip](/zip/python-net/)

