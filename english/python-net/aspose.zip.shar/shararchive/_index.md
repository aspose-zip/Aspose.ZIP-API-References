---
title: SharArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.shar/shararchive/
---

## SharArchive class

This class represents a shar archive file.

The SharArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-341014af55c46d913dc7"></a>`SharArchive() -> None`|Initializes a new instance of the [SharArchive](/zip/python-net/aspose.zip.shar/shararchive/) class.|
|<a id="member-__init__-ec4edd0bc3cacf29a542"></a>`SharArchive(path: str \| os.PathLike[str], /) -> None`|Initializes a new instance of the [SharArchive](/zip/python-net/aspose.zip.shar/shararchive/) class prepared for decompressing.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-c9b9a377eac690e88d59"></a>`entries (read: typing.Sequence[aspose.zip.shar.SharEntry])`|Gets entries of [SharEntry](/zip/python-net/aspose.zip.shar/sharentry/) type constituting the archive.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-create_entries"></a><a id="member-create_entries-5610b5b12e2bbf62e48a"></a>`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.shar.SharArchive`|Adds to the archive all the files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-82956a5b7b6d6fbbc0bf"></a>`create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.shar.SharEntry`|Create a single entry within the archive.|
|<a id="member-create_entry-3d317038caac5fbbb979"></a>`create_entry(name: str, source_path: str \| os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.shar.SharEntry`|Create a single entry within the archive.|
|<a id="member-delete_entry"></a><a id="member-delete_entry-6f0f4bd80363ada77959"></a>`delete_entry(entry: aspose.zip.shar.SharEntry, /) -> aspose.zip.shar.SharArchive`|Removes the first occurrence of a specific entry from the entry list.|
|<a id="member-delete_entry-b9959f3d901e396831fc"></a>`delete_entry(entry_index: int, /) -> aspose.zip.shar.SharArchive`|Removes the entry from the entry list by index.|
|<a id="member-save"></a><a id="member-save-63cc3953d29401b0f760"></a>`save(output: typing.BinaryIO, /) -> None`|Saves archive to the stream provided.|
|<a id="member-save-7a87642dedb88999c864"></a>`save(destination_file_name: str \| os.PathLike[str], /) -> None`|Saves archive to a destination file provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-d6b921caa6e12e221b5b"></a>`__enter__() -> aspose.zip.shar.SharArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

### See Also

* namespace [aspose.zip.shar](/zip/python-net/aspose.zip.shar/)
* assembly [Aspose.Zip](/zip/python-net/)

