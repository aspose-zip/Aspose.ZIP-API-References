---
title: EggEntryPlain
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip.egg/eggentryplain/
---

## EggEntryPlain class

EGG entry that can be decompressed without decryption.

**Inheritance:** [aspose.zip.egg.EggEntry](/zip/python-net/aspose.zip.egg/eggentry/)

The EggEntryPlain type exposes the following members:

## Inherited from [EggEntry](/zip/python-net/aspose.zip.egg/eggentry/)

### Properties
| Name | Description |
| :- | :- |
|[`compressed_size (read: int)`](/zip/python-net/aspose.zip.egg/eggentry/#member-compressed_size-bf6eec9aca3cc05df0ab)|Gets the compressed size of the entry.|
|[`is_directory (read: bool)`](/zip/python-net/aspose.zip.egg/eggentry/#member-is_directory-926d2d7b03c65cc88e2c)|Gets a value indicating whether this entry represents a directory.|
|[`length (read: int \| None)`](/zip/python-net/aspose.zip.egg/eggentry/#member-length-2d198c546e45ede7d613)|Gets the length of the entry in bytes.|
|[`modification_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.egg/eggentry/#member-modification_time-0b625b00e398e56dcf70)|Gets or sets last modified date and time.|
|[`name (read: str)`](/zip/python-net/aspose.zip.egg/eggentry/#member-name-c35e26ded0ecf5a176f1)|Gets the name of the entry within the archive.|
|[`uncompressed_size (read: int)`](/zip/python-net/aspose.zip.egg/eggentry/#member-uncompressed_size-07c6c5de087a1e5fa2a0)|Gets the uncompressed size of the entry.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](/zip/python-net/aspose.zip.egg/eggentry/#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](/zip/python-net/aspose.zip.egg/eggentry/#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`open() -> typing.BinaryIO`](/zip/python-net/aspose.zip.egg/eggentry/#member-open-4ef9083ee407a24c2366)|Opens the entry for extraction and provides a stream with decompressed entry content.|
|[`__repr__() -> str`](/zip/python-net/aspose.zip.egg/eggentry/#member-__repr__-614fd5bd7cb9c982df40)|Returns a string representation of the object.|

### See Also

* namespace [aspose.zip.egg](/zip/python-net/aspose.zip.egg/)
* assembly [Aspose.Zip](/zip/python-net/)

