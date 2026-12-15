---
title: Archive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip/archive/
---

## Archive class

This class represents a zip archive file. Use it to compose, extract, or update zip archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The Archive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`Archive(new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> None`](#member-__init__-5c93b72277d3b726b3f3)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class with optional settings for its entries.|
|[`Archive(source_stream: typing.BinaryIO, load_options: aspose.zip.ArchiveLoadOptions \| None = None, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> None`](#member-__init__-50294b53b7ab6d729ebd)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.|
|[`Archive(path: str \| os.PathLike[str], load_options: aspose.zip.ArchiveLoadOptions \| None = None, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> None`](#member-__init__-1cbf83f20f761e4f8625)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.|
|[`Archive(main_segment: str \| os.PathLike[str], segments_in_order: typing.Sequence[str], load_options: aspose.zip.ArchiveLoadOptions \| None = None, /) -> None`](#member-__init__-a2a702024740145aea5e)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class from multi-volume ZIP archive and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|[`comment (read: str)`](#member-comment-1a320b65fe4acafac230)|Gets comment for the whole archive.|
|[`entries (read: typing.Sequence[aspose.zip.ArchiveEntry])`](#member-entries-e2c7e0826ab76278f0db)|Gets entries of [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|[`new_entry_settings (read: aspose.zip.saving.ArchiveEntrySettings)`](#member-new_entry_settings-17f7601947935d5a818a)|Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items.|
### Methods
| Name | Description |
| :- | :- |
|[`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.Archive`](#member-create_entries-717274498de2cf1b2563)|Add to the archive all files and directories recursively in the directory given.|
|[`create_entry(name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> aspose.zip.ArchiveEntry`](#member-create_entry-7e9b16ebc25d3f1ea679)|Create a single entry within the archive.|
|[`create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> aspose.zip.ArchiveEntry`](#member-create_entry-ee405e809ad41f92ca65)|Create a single entry within the archive.|
|[`create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings, file_info: str \| os.PathLike[str], /) -> aspose.zip.ArchiveEntry`](#member-create_entry-1cd8db650281bef6b534)|Create a single entry within the archive.|
|[`create_entry(name: str, path: str \| os.PathLike[str], open_immediately: bool = False, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings \| None = None, /) -> aspose.zip.ArchiveEntry`](#member-create_entry-e620fd70f02306a62975)|Create a single entry within the archive.|
|[`delete_entry(entry: aspose.zip.ArchiveEntry, /) -> aspose.zip.Archive`](#member-delete_entry-a5e9c05f229f5973ba43)|Removes the first occurrence of the specific entry from the entry list.|
|[`delete_entry(entry_index: int, /) -> aspose.zip.Archive`](#member-delete_entry-e273ce0cfb58c81d49e9)|Removes the entry from the entry list by index.|
|[`extract_to_directory(arg0: str \| os.PathLike[str]) -> None`](#member-extract_to_directory-8a1cad4c5f3cb369a44a)|Extracts all the files in the archive to the directory provided.|
|[`save(output_stream: typing.BinaryIO, save_options: aspose.zip.saving.ArchiveSaveOptions \| None = None, /) -> None`](#member-save-1170530ba73b64e8180c)|Saves archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.saving.ArchiveSaveOptions \| None = None, /) -> None`](#member-save-88ad8a4295b1c97d67ca)|Saves archive to the destination file provided.|
|[`save_split(volume_stream_provider: aspose.zip.saving.IVolumeStreamProvider, options: aspose.zip.saving.SplitArchiveSaveOptions, /) -> None`](#member-save_split-f4abcf134a4cdda3152a)|Saves a multi-volume archive to streams supplied by a volume provider.|
|[`save_split(destination_directory: str \| os.PathLike[str], options: aspose.zip.saving.SplitArchiveSaveOptions, /) -> None`](#member-save_split-aff1f846e373c43ab082)|Saves multi-volume archive to destination directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-779a9bc6c3edb418c0bd"></a>`__enter__() -> aspose.zip.Archive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-5c93b72277d3b726b3f3"></a>

### `Archive(new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> None`

#### Parameters

`new_entry_settings` — Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items. If not specified, the most common Deflate compression without encryption would be used.

<a id="member-__init__-50294b53b7ab6d729ebd"></a>

### `Archive(source_stream: typing.BinaryIO, load_options: aspose.zip.ArchiveLoadOptions | None = None, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`load_options` — Options to load existing archive with.

`new_entry_settings` — Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items. If not specified, the most common Deflate compression without encryption would be used.

#### Raises

`ValueError` — `source_stream` is not seekable, when loaded without [aspose.zip.ArchiveLoadOptions.forward\_only](/zip/python-net/aspose.zip/archiveloadoptions/#member-forward_only-95fbe405691eeee85cc8) set.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Encryption header for AES contradicts WinZip compression method.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — Thrown when archive is loaded from read-only stream in evaluation mode.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.ArchiveEntry.open](/zip/python-net/aspose.zip/archiveentry/#member-open-6f3acd7e75507ebcbcc4) method for decompressing.

<a id="member-__init__-1cbf83f20f761e4f8625"></a>

### `Archive(path: str | os.PathLike[str], load_options: aspose.zip.ArchiveLoadOptions | None = None, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> None`

#### Parameters

`path` — The fully qualified or the relative path to the archive file.

`load_options` — Options to load existing archive with.

`new_entry_settings` — Compression and encryption settings used for newly added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) items. If not specified, the most common Deflate compression without encryption would be used.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The file is corrupted.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.ArchiveEntry.open](/zip/python-net/aspose.zip/archiveentry/#member-open-6f3acd7e75507ebcbcc4) method for decompressing.

<a id="member-__init__-a2a702024740145aea5e"></a>

### `Archive(main_segment: str | os.PathLike[str], segments_in_order: typing.Sequence[str], load_options: aspose.zip.ArchiveLoadOptions | None = None, /) -> None`

#### Parameters

`main_segment` — Path to the last segment of multi-volume archive with the central directory. 

Usually this segment has \*.zip extension and smaller than others.

`segments_in_order` — Paths to each segment but the last of multi-volume zip archive respecting order. 

Usually they named filename.z01, filename.z02, ..., filename.z(n-1).

`load_options` — Options to load existing archive with.

#### Raises

`EOFError` — Cannot load ZIP headers because provided files are corrupted.

`FileNotFoundError` — The specified path is invalid, (for example, it is on an unmapped drive).

`FileNotFoundError` — The file specified in path was not found.

`OSError` — An I/O error occurred while opening the file.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

`PermissionError` — Path specified a directory. -or- The caller does not have the required permission.

<a id="member-comment"></a><a id="member-comment-1a320b65fe4acafac230"></a>

### `comment (read: str)`

#### Remarks

If [aspose.zip.ArchiveLoadOptions.encoding](/zip/python-net/aspose.zip/archiveloadoptions/#member-encoding-b8d58ae58bcbe028fded) is provided, is decoded using it. Otherwise, UTF-8 is used.

<a id="member-entries"></a><a id="member-entries-e2c7e0826ab76278f0db"></a>

### `entries (read: typing.Sequence[aspose.zip.ArchiveEntry])`

#### Raises

`RuntimeError` — The archive is opened from raed only stream.

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-new_entry_settings"></a><a id="member-new_entry_settings-17f7601947935d5a818a"></a>

### `new_entry_settings (read: aspose.zip.saving.ArchiveEntrySettings)`

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

<a id="member-create_entries"></a><a id="member-create_entries-717274498de2cf1b2563"></a>

### `create_entries(source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.Archive`

#### Parameters

`source_directory` — Directory to compress.

`include_root_directory` — Indicates whether to include the root directory itself or not.

#### Returns

The archive with entries composed.

#### Raises

`RuntimeError` — Thrown if the archive has been disposed.

`ValueError` — `source_directory` contains invalid characters such as ", &lt;, &gt;, or |.

`ValueError` — `source_directory` is `null`.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length.

<a id="member-create_entry"></a><a id="member-create_entry-7e9b16ebc25d3f1ea679"></a>

### `create_entry(name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> aspose.zip.ArchiveEntry`

#### Parameters

`name` — The name of the entry.

`stream_provider` — The method providing input stream for the entry.

`new_entry_settings` — Compression and encryption settings used for added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) item.

#### Returns

Zip entry instance.

#### Raises

`RuntimeError` — Thrown if the archive has been disposed.

`ValueError` — Thrown when `name` is null or empty, or `stream_provider` is null.

`RuntimeError` — Thrown when the archive does not support entry addition.

#### Remarks

This method is for .NET Framework 4.0 and above and for .NET Standard 2.0 version.

<a id="member-create_entry-ee405e809ad41f92ca65"></a>

### `create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> aspose.zip.ArchiveEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

`new_entry_settings` — Compression and encryption settings used for added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) item.

#### Returns

Zip entry instance.

#### Raises

`RuntimeError` — Thrown if the archive has been disposed.

`RuntimeError` — Thrown when the entry addition is not valid due to the current state of the archive.

<a id="member-create_entry-1cd8db650281bef6b534"></a>

### `create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings, file_info: str | os.PathLike[str], /) -> aspose.zip.ArchiveEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

`new_entry_settings` — Compression and encryption settings used for added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) item.

`file_info` — The metadata of file or folder to be compressed.

#### Returns

Zip entry instance.

#### Raises

`RuntimeError` — Both `source` and `file_info` are null or `source` is null and `file_info` stands for directory.

`RuntimeError` — Thrown if the archive has been disposed.

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `file_info` parameter does not affect the entry name.

 

`file_info` can refer to System.IO.DirectoryInfo if the entry is directory.

<a id="member-create_entry-e620fd70f02306a62975"></a>

### `create_entry(name: str, path: str | os.PathLike[str], open_immediately: bool = False, new_entry_settings: aspose.zip.saving.ArchiveEntrySettings | None = None, /) -> aspose.zip.ArchiveEntry`

#### Parameters

`name` — The name of the entry.

`path` — The fully qualified name of the new file, or the relative file name to be compressed.

`open_immediately` — True, if open the file immediately, otherwise open the file on archive saving.

`new_entry_settings` — Compression and encryption settings used for added [ArchiveEntry](/zip/python-net/aspose.zip/archiveentry/) item.

#### Returns

Zip entry instance.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`RuntimeError` — Thrown if the archive has been disposed.

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is saved.

<a id="member-delete_entry"></a><a id="member-delete_entry-a5e9c05f229f5973ba43"></a>

### `delete_entry(entry: aspose.zip.ArchiveEntry, /) -> aspose.zip.Archive`

#### Parameters

`entry` — The entry to remove from the entries list.

#### Returns

The archive with the entry deleted.

#### Raises

`RuntimeError` — The archive is disposed.

`RuntimeError` — Thrown when the entry deletion is not valid due to the current state of the archive.

<a id="member-delete_entry-e273ce0cfb58c81d49e9"></a>

### `delete_entry(entry_index: int, /) -> aspose.zip.Archive`

#### Parameters

`entry_index` — The zero-based index of the entry to remove.

#### Returns

The archive with the entry deleted.

#### Raises

`RuntimeError` — Archive is disposed.

`ValueError` — `entry_index` is less than 0.-or- `entry_index` is equal to or greater than `Entries` count.

`RuntimeError` — Thrown when the entry deletion is not valid due to the current state of the archive.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>

### `extract_to_directory(arg0: str | os.PathLike[str]) -> None`

#### Parameters

`arg0` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — `arg0` is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — `arg0` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — Wrong password has been supplied. - or - Archive is corrupted.

`RuntimeError` — Archive has been disposed and cannot be used.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-save"></a><a id="member-save-1170530ba73b64e8180c"></a>

### `save(output_stream: typing.BinaryIO, save_options: aspose.zip.saving.ArchiveSaveOptions | None = None, /) -> None`

#### Parameters

`output_stream` — Destination stream.

`save_options` — Options for archive saving.

#### Raises

`ValueError` — `output_stream` is not writable.

`RuntimeError` — The archive is disposed.

`RuntimeError` — Thrown when applied encryption to already encrypted entries.

#### Remarks

`output_stream` must be writable.

<a id="member-save-88ad8a4295b1c97d67ca"></a>

### `save(destination_file_name: str | os.PathLike[str], save_options: aspose.zip.saving.ArchiveSaveOptions | None = None, /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`save_options` — Options for archive saving.

#### Raises

`ValueError` — `destination_file_name` is null.

`ValueError` — The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `destination_file_name` is denied.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `destination_file_name` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`RuntimeError` — Thrown if the archive has been disposed.

`RuntimeError` — Thrown when applied encryption to already encrypted entries.

#### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

<a id="member-save_split"></a><a id="member-save_split-f4abcf134a4cdda3152a"></a>

### `save_split(volume_stream_provider: aspose.zip.saving.IVolumeStreamProvider, options: aspose.zip.saving.SplitArchiveSaveOptions, /) -> None`

#### Parameters

`volume_stream_provider` — The provider of destination streams for the archive volumes.

`options` — Options for archive saving. [aspose.zip.saving.SplitArchiveSaveOptions.file\_name](/zip/python-net/aspose.zip.saving/splitarchivesaveoptions/#member-file_name-d818d2831dfb282c4ae3) is ignored.

#### Raises

`ValueError` — `volume_stream_provider` or `options` is null.

`RuntimeError` — This archive was opened from an existing source, or the provider returns a null or non-writable stream.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — The archive uses XZ compression.

`RuntimeError` — The archive is disposed.

#### Remarks

The supplied streams do not need to support seeking.

 

Each completed volume is flushed, passed to [aspose.zip.saving.IVolumeStreamProvider.volume\_completed](/zip/python-net/aspose.zip.saving/ivolumestreamprovider/#member-volume_completed-b7749f94a4141b6e8133), and then disposed.

 

Cannot make an existing archive multi-volume. XZ compression is not supported by this overload because it requires seeking.

<a id="member-save_split-aff1f846e373c43ab082"></a>

### `save_split(destination_directory: str | os.PathLike[str], options: aspose.zip.saving.SplitArchiveSaveOptions, /) -> None`

#### Parameters

`destination_directory` — The path to the directory where archive segments to be created.

`options` — Options for archive saving, including file name.

#### Raises

`RuntimeError` — This archive was opened from the existing source.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — This archive is both compressed with XZ method and encrypted.

`ValueError` — `destination_directory` is null.

`ValueError` — `destination_directory` contains invalid characters such as ", &gt;, &lt;, or |.

`OSError` — The specified path exceeds the system-defined maximum length.

`RuntimeError` — The archive is disposed.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

#### Remarks

This method composes several (`n`) files filename.z01, filename.z02, ..., filename.z(n-1), filename.zip.

 

Cannot make existing archive multi-volume.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

