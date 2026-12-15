---
title: CabEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.cab/cabentry/
---

## CabEntry class

Represents a single file within CAB archive.

**Inheritance:** [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The CabEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-length"></a><a id="member-length-197818f9d3b6fe064688"></a>`length (read: int)`|Gets the length of the entry in bytes.|
|<a id="member-modification_time"></a><a id="member-modification_time-0b625b00e398e56dcf70"></a>`modification_time (read: datetime.datetime)`|Gets last modified date and time.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry within the archive.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>`extract(destination: typing.BinaryIO, /) -> None`|Extracts the entry to the stream provided.|
|<a id="member-extract-4408f462fcbd2927374e"></a>`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`|Extracts the entry to the filesystem by the path provided.|
|<a id="member-open"></a><a id="member-open-4ef9083ee407a24c2366"></a>`open() -> typing.BinaryIO`|Opens the entry for extraction and provides a stream with entry content.|
|<a id="member-__repr__"></a><a id="member-__repr__-614fd5bd7cb9c982df40"></a>`__repr__() -> str`|Returns a string representation of the object.|

### See Also

* namespace [aspose.zip.cab](/zip/python-net/aspose.zip.cab/)
* assembly [Aspose.Zip](/zip/python-net/)

