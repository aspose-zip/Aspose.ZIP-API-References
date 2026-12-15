---
title: AppleArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.apple/applearchive/
---

## AppleArchive class

This class represents an Apple Archive (.aar) file. Use it to compose Apple Archive files.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The AppleArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`AppleArchive(new_entry_settings: aspose.zip.apple.AppleArchiveEntrySettings \| None = None, /) -> None`](#member-__init__-b7f5c4e767a4ed8f053d)|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class with settings used for composed entries.|
|[`AppleArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.apple.AppleArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-2c3eeebeae0fd8c5b941)|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class and composes an entry list can be extracted from the archive.|
|[`AppleArchive(path: str \| os.PathLike[str], load_options: aspose.zip.apple.AppleArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-dec1eae2383fd0ca6267)|Initializes a new instance of the [AppleArchive](/zip/python-net/aspose.zip.apple/applearchive/) class and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-e33fc0455fc72de22449"></a>`entries (read: typing.Sequence[aspose.zip.apple.AppleArchiveEntry])`|Gets entries constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-is_solid"></a><a id="member-is_solid-e5c510fee899bfa7cc3f"></a>`is_solid (read: bool)`|Gets a value indicating whether the archive uses solid compression. In solid mode, all entry data is compressed as a single stream and individual entry extraction is not available. Use [aspose.zip.IArchive.extract\_to\_directory](/zip/python-net/aspose.zip/iarchive/#member-extract_to_directory-1c74f84d04012752393d) instead.|
|<a id="member-new_entry_settings"></a><a id="member-new_entry_settings-5b66b2c5af0a8a681705"></a>`new_entry_settings (read: aspose.zip.apple.AppleArchiveEntrySettings)`|Gets settings used for newly composed entries.|
### Methods
| Name | Description |
| :- | :- |
|[`create_entries(directory: str \| os.PathLike[str], include_root_directory: bool = True) -> aspose.zip.apple.AppleArchive`](#member-create_entries-ad08895d9b6ecbcea683)|Adds to the archive all files and directories recursively in the directory given.|
|[`create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.apple.AppleArchiveEntry`](#member-create_entry-275c2a8235ffcd276f54)|Creates a single entry within the archive.|
|[`create_entry(name: str, path: str \| os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.apple.AppleArchiveEntry`](#member-create_entry-957f20e96be8549cf6dc)|Creates a single entry within the archive.|
|[`extract_to_directory(destination_directory: str \| os.PathLike[str], /) -> None`](#member-extract_to_directory-1c74f84d04012752393d)|Extracts all the files in the archive to the directory provided.|
|[`save(output: typing.BinaryIO, /) -> None`](#member-save-63cc3953d29401b0f760)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], /) -> None`](#member-save-7a87642dedb88999c864)|Saves archive to a destination file provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-a5a13ac744ca6e8d2d92"></a>`__enter__() -> aspose.zip.apple.AppleArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-b7f5c4e767a4ed8f053d"></a>

### `AppleArchive(new_entry_settings: aspose.zip.apple.AppleArchiveEntrySettings | None = None, /) -> None`

#### Parameters

`new_entry_settings` — Settings used when composing a new Apple Archive.

<a id="member-__init__-2c3eeebeae0fd8c5b941"></a>

### `AppleArchive(source_stream: typing.BinaryIO, load_options: aspose.zip.apple.AppleArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `source_stream` is null.

`ValueError` — `source_stream` is not seekable.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — `source_stream` is not a valid Apple Archive.

`EOFError` — The stream ends unexpectedly during parsing of the archive entries.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.apple.AppleArchive.extract\_to\_directory](/zip/python-net/aspose.zip.apple/applearchive/#member-extract_to_directory-1c74f84d04012752393d) and [aspose.zip.apple.AppleArchiveEntry.open](/zip/python-net/aspose.zip.apple/applearchiveentry/#member-open-4ef9083ee407a24c2366) methods for decompressing.

<a id="member-__init__-dec1eae2383fd0ca6267"></a>

### `AppleArchive(path: str | os.PathLike[str], load_options: aspose.zip.apple.AppleArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`path` — The fully qualified or the relative path to the archive file.

`load_options` — Options to load existing archive with.

#### Raises

`ValueError` — `path` is null.

`FileNotFoundError` — The file is not found.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — `path` is not a valid Apple Archive.

`EOFError` — The stream ends unexpectedly during parsing of the archive entries.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.apple.AppleArchive.extract\_to\_directory](/zip/python-net/aspose.zip.apple/applearchive/#member-extract_to_directory-1c74f84d04012752393d) and [aspose.zip.apple.AppleArchiveEntry.open](/zip/python-net/aspose.zip.apple/applearchiveentry/#member-open-4ef9083ee407a24c2366) methods for decompressing.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-create_entries"></a><a id="member-create_entries-ad08895d9b6ecbcea683"></a>

### `create_entries(directory: str | os.PathLike[str], include_root_directory: bool = True) -> aspose.zip.apple.AppleArchive`

#### Parameters

`directory` — Directory to compress.

`include_root_directory` — Indicates whether to include the root directory itself or not.

#### Returns

The archive with entries composed.

<a id="member-create_entry"></a><a id="member-create_entry-275c2a8235ffcd276f54"></a>

### `create_entry(name: str, source: typing.BinaryIO, /) -> aspose.zip.apple.AppleArchiveEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

#### Returns

Apple Archive entry instance.

#### Raises

`RuntimeError` — The archive has been disposed.

`ValueError` — `name` is empty.

`ValueError` — `source` is `null`.

<a id="member-create_entry-957f20e96be8549cf6dc"></a>

### `create_entry(name: str, path: str | os.PathLike[str], open_immediately: bool = False, /) -> aspose.zip.apple.AppleArchiveEntry`

#### Parameters

`name` — The name of the entry.

`path` — The path to the file to compress.

`open_immediately` — True, if open the file immediately, otherwise open the file on archive saving.

#### Returns

Apple Archive entry instance.

#### Raises

`RuntimeError` — The archive has been disposed.

`ValueError` — `name` is empty.

`ValueError` — `path` is `null`.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-1c74f84d04012752393d"></a>

### `extract_to_directory(destination_directory: str | os.PathLike[str], /) -> None`

#### Parameters

`destination_directory` — The path to the directory to place the extracted files in.

#### Raises

`EOFError` — The stream ends unexpectedly during extraction of a solid archive.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive data is malformed, an entry path is unsafe, or a symbolic link is unsafe.

<a id="member-save"></a><a id="member-save-63cc3953d29401b0f760"></a>

### `save(output: typing.BinaryIO, /) -> None`

#### Parameters

`output` — Destination stream.

#### Raises

`RuntimeError` — The archive has been disposed.

`ValueError` — `output` is `null`.

`ValueError` — `output` is not writable.

`ValueError` — Configured LZ4 or Zlib block size is not positive.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — Compression settings are missing or unsupported, direct composition uses a non-seekable stream, or entry/archive size exceeds current Apple Archive limits.

#### Remarks

`output` must be writable. Some compression settings, such as LZ4, also require a seekable stream.

<a id="member-save-7a87642dedb88999c864"></a>

### `save(destination_file_name: str | os.PathLike[str], /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created.

#### Raises

`RuntimeError` — The archive has been disposed.

`ValueError` — `destination_file_name` is invalid.

`ValueError` — `destination_file_name` is `null`.

`ValueError` — Configured LZ4 or Zlib block size is not positive.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — Compression settings are missing or unsupported, direct composition uses a non-seekable stream, or entry/archive size exceeds current Apple Archive limits.

### Remarks

Apple and Apple Archive are trademarks of Apple Inc.

### See Also

* namespace [aspose.zip.apple](/zip/python-net/aspose.zip.apple/)
* assembly [Aspose.Zip](/zip/python-net/)

