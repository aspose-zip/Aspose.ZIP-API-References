---
title: UueArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.uue/uuearchive/
---

## UueArchive class

This class represents uuencoded file.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/), [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The UueArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-b27ab29cd4fdf9aa441a"></a>`UueArchive() -> None`|Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class prepared for encoding.|
|<a id="member-__init__-4e75064c7ebe7ed6bcc2"></a>`UueArchive(source_stream: typing.BinaryIO, /) -> None`|Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class prepared for decoding.|
|<a id="member-__init__-1b7b370ef9a4ade71e8a"></a>`UueArchive(path: str \| os.PathLike[str], /) -> None`|Initializes a new instance of the [UueArchive](/zip/python-net/aspose.zip.uue/uuearchive/) class.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Name of the original file.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>`extract(destination: typing.BinaryIO, /) -> None`|Extracts the archive to the stream provided.|
|<a id="member-extract-4408f462fcbd2927374e"></a>`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`|Extracts the archive to the file by path.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`|Extracts content of the archive to the directory provided.|
|<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>`open() -> typing.BinaryIO`|Opens the archive for decoding and provides a stream with archive content.|
|<a id="member-save"></a><a id="member-save-a70cdf33c895db5e232e"></a>`save(output_stream: typing.BinaryIO, save_options: aspose.zip.uue.UueSaveOptions \| None = None, /) -> None`|Saves archive to the stream provided.|
|<a id="member-save-4bc7623dd340050c8a2a"></a>`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.uue.UueSaveOptions \| None = None, /) -> None`|Saves archive to a destination file provided.|
|<a id="member-set_source"></a><a id="member-set_source-1820724610f8e597102b"></a>`set_source(source: typing.BinaryIO, /) -> None`|Sets the content to be encoded within the archive.|
|<a id="member-set_source-37834c71ad3448bd12a2"></a>`set_source(path: str \| os.PathLike[str], /) -> None`|Sets the content to be encoded within the archive.|
|<a id="member-__enter__"></a><a id="member-__enter__-59529edee8c440707447"></a>`__enter__() -> aspose.zip.uue.UueArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.uue](/zip/python-net/aspose.zip.uue/)
* assembly [Aspose.Zip](/zip/python-net/)

