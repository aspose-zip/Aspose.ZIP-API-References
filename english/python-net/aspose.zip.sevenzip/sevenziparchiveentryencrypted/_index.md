---
title: SevenZipArchiveEntryEncrypted
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip.sevenzip/sevenziparchiveentryencrypted/
---

## SevenZipArchiveEntryEncrypted class

SevenZip archive entry that needs to be compressed with encryption or decompressed with decryption.

**Inheritance:** [aspose.zip.sevenzip.SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/)

The SevenZipArchiveEntryEncrypted type exposes the following members:

## Inherited from [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/)

### Properties
| Name | Description |
| :- | :- |
|[`compressed_size (read: int)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-compressed_size-bf6eec9aca3cc05df0ab)|Gets the size of a compressed file.|
|[`compression_settings (read: aspose.zip.saving.SevenZipCompressionSettings)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-compression_settings-8f9afd84704bfd6aa914)|Gets settings for compression or decompression.|
|[`is_directory (read: bool)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-is_directory-926d2d7b03c65cc88e2c)|Gets a value indicating whether the entry represents a directory.|
|[`length (read: int \| None)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-length-2d198c546e45ede7d613)|Gets the length of the entry in bytes.|
|[`modification_time (read: datetime.datetime)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-modification_time-0b625b00e398e56dcf70)|Gets last modified date and time.|
|[`name (read: str)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry within the archive.|
|[`uncompressed_size (read: int)`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-uncompressed_size-07c6c5de087a1e5fa2a0)|Gets size of an original file.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, /) -> None`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`extract(destination: typing.BinaryIO, password: str \| None = None, /) -> None`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-extract-a20fb18f6b82c2bbee5a)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], password: str \| None = None, /) -> pathlib.Path`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-extract-bddf154a91afd8821b0d)|Extracts the entry to the filesystem by the path provided.|
|[`open(password: str \| None = None) -> typing.BinaryIO`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-open-6f3acd7e75507ebcbcc4)|Opens the entry for extraction and provides a stream with entry content.|
|[`__repr__() -> str`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-__repr__-614fd5bd7cb9c982df40)|Returns a string representation of the object.|
### Events
| Name | Description |
| :- | :- |
|[`compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/#member-compression_progressed-5d47e225cff8138f8470) ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream compressed.|

### Remarks

Cast an [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) instance to [SevenZipArchiveEntryEncrypted](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentryencrypted/) to determine whether the entry encrypted or not.

### See Also

* namespace [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* assembly [Aspose.Zip](/zip/python-net/)

