---
title: RarArchiveEntryEncrypted
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.rar/rararchiveentryencrypted/
---

## RarArchiveEntryEncrypted class

Zip entry that needs to be decompressed with decryption.

**Inheritance:** [aspose.zip.rar.RarArchiveEntry](/zip/python-net/aspose.zip.rar/rararchiveentry/)

The RarArchiveEntryEncrypted type exposes the following members:

## Inherited from [RarArchiveEntry](/zip/python-net/aspose.zip.rar/rararchiveentry/)

### Properties
| Name | Description |
| :- | :- |
|[`compressed_size (read: int)`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-compressed_size-bf6eec9aca3cc05df0ab)|Gets the size of a compressed file.|
|[`creation_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-creation_time-709dadf49921d2e20db0)|Gets creation date and time.|
|[`is_directory (read: bool)`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-is_directory-926d2d7b03c65cc88e2c)|Gets a value indicating whether the entry represents a directory.|
|[`last_access_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-last_access_time-cb13dbaffdfce97c291e)|Gets last access date and time.|
|[`length (read: int \| None)`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-length-2d198c546e45ede7d613)|Gets the length of the entry in bytes.|
|[`modification_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-modification_time-0b625b00e398e56dcf70)|Gets last modified date and time.|
|[`name (read: str)`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry within the archive.|
|[`uncompressed_size (read: int)`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-uncompressed_size-07c6c5de087a1e5fa2a0)|Gets the size of an original file.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`extract(destination: typing.BinaryIO, password: str \| None = None, /) -> None`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-extract-a20fb18f6b82c2bbee5a)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], password: str \| None = None, /) -> pathlib.Path`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-extract-bddf154a91afd8821b0d)|Extracts the entry to the filesystem by the path provided.|
|[`open(password: str \| None = None) -> typing.BinaryIO`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-open-6f3acd7e75507ebcbcc4)|Opens the entry for extraction and provides a stream with decompressed entry content.|
|[`__repr__() -> str`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-__repr__-614fd5bd7cb9c982df40)|Returns a string representation of the object.|
### Events
| Name | Description |
| :- | :- |
|[`extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`](/zip/python-net/aspose.zip.rar/rararchiveentry/#member-extraction_progressed-699c5923cfed0548dc25) ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream extracted.|

### Remarks

Cast a [RarArchiveEntry](/zip/python-net/aspose.zip.rar/rararchiveentry/) instance to [RarArchiveEntryEncrypted](/zip/python-net/aspose.zip.rar/rararchiveentryencrypted/) to determine whether the entry encrypted or not.

### See Also

* namespace [aspose.zip.rar](/zip/python-net/aspose.zip.rar/)
* assembly [Aspose.Zip](/zip/python-net/)

