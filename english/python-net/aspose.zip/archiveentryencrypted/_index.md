---
title: ArchiveEntryEncrypted
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.zip/archiveentryencrypted/
---

## ArchiveEntryEncrypted class

Zip entry that needs to be compressed with encryption or decompressed with decryption.

**Inheritance:** [aspose.zip.ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/)

The ArchiveEntryEncrypted type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-encryption_settings"></a><a id="member-encryption_settings-9521d797e305ebfe97c5"></a>`encryption_settings (read: aspose.zip.saving.EncryptionSettings)`|Gets settings for encryption or decryption.|

## Inherited from [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/)

### Properties
| Name | Description |
| :- | :- |
|[`comment (read: str)`](/zip/python-net/aspose.zip/archiveentry/#member-comment-1a320b65fe4acafac230)|Gets comment of the entry within archive.|
|[`compressed_size (read: int)`](/zip/python-net/aspose.zip/archiveentry/#member-compressed_size-bf6eec9aca3cc05df0ab)|Gets size of the compressed file.|
|[`compression_settings (read: aspose.zip.saving.CompressionSettings)`](/zip/python-net/aspose.zip/archiveentry/#member-compression_settings-13779efed32ffb4d74de)|Gets settings for compression or decompression.|
|[`data_source (read: typing.BinaryIO)`](/zip/python-net/aspose.zip/archiveentry/#member-data_source-6df6e20b714e1c714551)|Source for the entry if the entry was added to the archive, not extracted.|
|[`is_directory (read: bool)`](/zip/python-net/aspose.zip/archiveentry/#member-is_directory-926d2d7b03c65cc88e2c)|Gets a value indicating whether the entry represents a directory.|
|[`length (read: int \| None)`](/zip/python-net/aspose.zip/archiveentry/#member-length-2d198c546e45ede7d613)|Gets the length of the entry in bytes.|
|[`modification_time (read: datetime.datetime; write: datetime.datetime)`](/zip/python-net/aspose.zip/archiveentry/#member-modification_time-a8373f362625e2af3896)|Gets or sets last modified date and time.|
|[`name (read: str)`](/zip/python-net/aspose.zip/archiveentry/#member-name-c35e26ded0ecf5a176f1)|Gets name of the entry within the archive.|
|[`uncompressed_size (read: int)`](/zip/python-net/aspose.zip/archiveentry/#member-uncompressed_size-07c6c5de087a1e5fa2a0)|Gets size of the original file.|
### Methods
| Name | Description |
| :- | :- |
|[`extract(destination: typing.BinaryIO, password: str \| None = None, /) -> None`](/zip/python-net/aspose.zip/archiveentry/#member-extract-a20fb18f6b82c2bbee5a)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], password: str \| None = None, /) -> pathlib.Path`](/zip/python-net/aspose.zip/archiveentry/#member-extract-bddf154a91afd8821b0d)|Extracts the entry to the filesystem by the path provided.|
|[`extract(destination: typing.BinaryIO, /) -> None`](/zip/python-net/aspose.zip/archiveentry/#member-extract-c3b66a25d8420f078968)|Extracts the entry to the stream provided.|
|[`extract(path: str \| os.PathLike[str], /) -> pathlib.Path`](/zip/python-net/aspose.zip/archiveentry/#member-extract-4408f462fcbd2927374e)|Extracts the entry to the filesystem by the path provided.|
|[`open(password: str \| None = None) -> typing.BinaryIO`](/zip/python-net/aspose.zip/archiveentry/#member-open-6f3acd7e75507ebcbcc4)|Opens the entry for extraction and provides a stream with decompressed entry content.|
|[`__repr__() -> str`](/zip/python-net/aspose.zip/archiveentry/#member-__repr__-614fd5bd7cb9c982df40)|Returns a string representation of the object.|
### Events
| Name | Description |
| :- | :- |
|[`compression_progressed(sender: typing.Any, e: aspose.zip.ProgressEventArgs) -> None`](/zip/python-net/aspose.zip/archiveentry/#member-compression_progressed-5d47e225cff8138f8470) ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream compressed.|
|[`extraction_progressed(sender: typing.Any, e: aspose.zip.ProgressCancelEventArgs) -> None`](/zip/python-net/aspose.zip/archiveentry/#member-extraction_progressed-72c4ec19e1f1a18e6e43) ([subscription](/zip/python-net/#event-subscription))|Raises when a portion of raw stream extracted.|

### Remarks

Cast an [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) instance to [ArchiveEntryEncrypted](/zip/python-net/aspose.zip/archiveentryencrypted/) to determine whether the entry encrypted or not.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

