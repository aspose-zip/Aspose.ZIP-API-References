---
title: AlzEntryEncrypted
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.zip.alz/alzentryencrypted/
---

## AlzEntryEncrypted class

ALZ entry that needs to be decrypted before decompression.

**Inheritance:** [aspose.zip.alz.AlzEntry](/zip/python-net/aspose.zip.alz/alzentry/)

The AlzEntryEncrypted type exposes the following members:

## Inherited from [AlzEntry](/zip/python-net/aspose.zip.alz/alzentry/)

### Properties
| Name | Description |
| :- | :- |
|[`compressed_size (read: int)`](/zip/python-net/aspose.zip.alz/alzentry/#member-compressed_size-bf6eec9aca3cc05df0ab)|Compressed size of the file data in bytes.|
|[`is_directory (read: bool)`](/zip/python-net/aspose.zip.alz/alzentry/#member-is_directory-926d2d7b03c65cc88e2c)|Returns true if this entry represents a directory.|
|[`length (read: int \| None)`](/zip/python-net/aspose.zip.alz/alzentry/#member-length-2d198c546e45ede7d613)|Gets the length of the entry in bytes.|
|[`name (read: str)`](/zip/python-net/aspose.zip.alz/alzentry/#member-name-c35e26ded0ecf5a176f1)|File name (without path).|
|[`uncompressed_size (read: int)`](/zip/python-net/aspose.zip.alz/alzentry/#member-uncompressed_size-07c6c5de087a1e5fa2a0)|Uncompressed size of the file data in bytes.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, password: str \| None = None, /) -> None`](/zip/python-net/aspose.zip.alz/alzentry/#member-extract-a20fb18f6b82c2bbee5a)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], password: str \| None = None, /) -> pathlib.Path`](/zip/python-net/aspose.zip.alz/alzentry/#member-extract-bddf154a91afd8821b0d)|Extracts the entry to the filesystem by the path provided.|
|[`extract(destination: typing.BinaryIO, /) -> None`](/zip/python-net/aspose.zip.alz/alzentry/#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](/zip/python-net/aspose.zip.alz/alzentry/#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`open(password: str \| None = None) -> typing.BinaryIO`](/zip/python-net/aspose.zip.alz/alzentry/#member-open-6f3acd7e75507ebcbcc4)|Opens the entry for extraction and provides a stream with decompressed entry content.|
|[`__repr__() -> str`](/zip/python-net/aspose.zip.alz/alzentry/#member-__repr__-614fd5bd7cb9c982df40)|Returns a string representation of the object.|

### See Also

* namespace [aspose.zip.alz](/zip/python-net/aspose.zip.alz/)
* assembly [Aspose.Zip](/zip/python-net/)

