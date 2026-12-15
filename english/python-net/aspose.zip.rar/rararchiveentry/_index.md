---
title: RarArchiveEntry
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip.rar/rararchiveentry/
---

## RarArchiveEntry class

Represents single file within archive.

**Inheritance:** [aspose.zip.IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/)

The RarArchiveEntry type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-compressed_size"></a><a id="member-compressed_size-bf6eec9aca3cc05df0ab"></a>`compressed_size (read: int)`|Gets the size of a compressed file.|
|<a id="member-creation_time"></a><a id="member-creation_time-709dadf49921d2e20db0"></a>`creation_time (read: datetime.datetime)`|Gets creation date and time.|
|<a id="member-is_directory"></a><a id="member-is_directory-926d2d7b03c65cc88e2c"></a>`is_directory (read: bool)`|Gets a value indicating whether the entry represents a directory.|
|<a id="member-last_access_time"></a><a id="member-last_access_time-cb13dbaffdfce97c291e"></a>`last_access_time (read: datetime.datetime)`|Gets last access date and time.|
|<a id="member-length"></a><a id="member-length-2d198c546e45ede7d613"></a>`length (read: int \| None)`|Gets the length of the entry in bytes.|
|<a id="member-modification_time"></a><a id="member-modification_time-0b625b00e398e56dcf70"></a>`modification_time (read: datetime.datetime)`|Gets last modified date and time.|
|<a id="member-name"></a><a id="member-name-c35e26ded0ecf5a176f1"></a>`name (read: str)`|Gets name of the entry within the archive.|
|<a id="member-uncompressed_size"></a><a id="member-uncompressed_size-07c6c5de087a1e5fa2a0"></a>`uncompressed_size (read: int)`|Gets the size of an original file.|
### Methods
| Name | Description |
| :- | :- |
|<a id="member-extract"></a><a id="member-extract-c3b66a25d8420f078968"></a>`extract(destination: typing.BinaryIO, /) -> None`|Extracts the entry to the stream provided.|
|<a id="member-extract-4408f462fcbd2927374e"></a>`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`|Extracts the entry to the filesystem by the path provided.|
|<a id="member-extract-a20fb18f6b82c2bbee5a"></a>`extract(destination: typing.BinaryIO, password: str \| None = None, /) -> None`|Extracts the entry to the stream provided.|
|<a id="member-extract-bddf154a91afd8821b0d"></a>`extract(path: str \| os.PathLike[str], password: str \| None = None, /) -> pathlib.Path`|Extracts the entry to the filesystem by the path provided.|
|<a id="member-open"></a><a id="member-open-6f3acd7e75507ebcbcc4"></a>`open(password: str \| None = None) -> typing.BinaryIO`|Opens the entry for extraction and provides a stream with decompressed entry content.|
|<a id="member-__repr__"></a><a id="member-__repr__-614fd5bd7cb9c982df40"></a>`__repr__() -> str`|Returns a string representation of the object.|
### Events
| Name | Description |
| :- | :- |
|<a id="member-extraction_progressed"></a><a id="member-extraction_progressed-699c5923cfed0548dc25"></a>`extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None` ([Event](/zip/python-net/aspose.zip/event/))|Raises when a portion of raw stream extracted.|

### Remarks

Cast a [RarArchiveEntry](/zip/python-net/aspose.zip.rar/rararchiveentry/) instance to [RarArchiveEntryEncrypted](/zip/python-net/aspose.zip.rar/rararchiveentryencrypted/) to determine whether the entry encrypted or not.

### See Also

* namespace [aspose.zip.rar](/zip/python-net/aspose.zip.rar/)
* assembly [Aspose.Zip](/zip/python-net/)

