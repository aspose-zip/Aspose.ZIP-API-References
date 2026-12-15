---
title: ArchiveFactory
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.zip/archivefactory/
---

## ArchiveFactory class

Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of archive.

The ArchiveFactory type exposes the following members:

## Own members

### Methods
| Name | Description |
| :- | :- |
|<a id="member-compress_directory"></a><a id="member-compress_directory-c46b157ea477cb8c3c73"></a>`static compress_directory(arg0: str \| os.PathLike[str], arg1: str, arg2: aspose.zip.archiveinfo.ArchiveFormat) -> None`|Compresses the specified directory into an archive file using the provided archive format.|
|<a id="member-get_archive"></a><a id="member-get_archive-b05712bca87f77dd65f9"></a>`static get_archive(stream: typing.BinaryIO, /) -> aspose.zip.IArchive`|Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of archive specified by the given stream.|
|<a id="member-get_archive-376592b0ca719f9fced3"></a>`static get_archive(stream: typing.BinaryIO, password: str, /) -> aspose.zip.IArchive`|Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of encrypted archive specified by the given stream.|
|<a id="member-get_archive-d64dec5aab7376c7fa97"></a>`static get_archive(path: str \| os.PathLike[str], /) -> aspose.zip.IArchive`|Detects the archive format and creates the appropriate [IArchive](/zip/python-net/aspose.zip/iarchive/) object according to the type of archive specified by the given path.|

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

