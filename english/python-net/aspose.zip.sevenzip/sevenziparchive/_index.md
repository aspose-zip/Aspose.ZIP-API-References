---
title: SevenZipArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.sevenzip/sevenziparchive/
---

## SevenZipArchive class

This class represents 7z archive file. Use it to compose and extract 7z archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

The SevenZipArchive type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|[`SevenZipArchive(new_entry_settings: aspose.zip.saving.SevenZipEntrySettings \| None = None, /) -> None`](#member-__init__-566350052d7266e5fd7b)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class with optional settings for its entries.|
|[`SevenZipArchive(source_stream: typing.BinaryIO, options: aspose.zip.sevenzip.SevenZipLoadOptions, /) -> None`](#member-__init__-37ca0489c330b481549b)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.|
|[`SevenZipArchive(source_stream: typing.BinaryIO, password: str \| None = None, /) -> None`](#member-__init__-6701406713533bb3c06a)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.|
|[`SevenZipArchive(path: str \| os.PathLike[str], options: aspose.zip.sevenzip.SevenZipLoadOptions, /) -> None`](#member-__init__-8b738a5bff5ecfeb7075)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.|
|[`SevenZipArchive(path: str \| os.PathLike[str], password: str \| None = None, /) -> None`](#member-__init__-b84a727a994dfe163834)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class and composes an entry list can be extracted from the archive.|
|[`SevenZipArchive(parts: typing.Sequence[str], password: str \| None = None, /) -> None`](#member-__init__-a3bbc8492999d5029d87)|Initializes a new instance of the [SevenZipArchive](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/) class from multi-volume 7z archive and composes an entry list can be extracted from the archive.|
### Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-cbbac2b0f01eda443b4e"></a>`entries (read: typing.Sequence[aspose.zip.sevenzip.SevenZipArchiveEntry])`|Gets entries of [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) type constituting the archive.|
|[`file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`](#member-file_entries-dd47d4acd01263270765)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>`format (read: aspose.zip.archiveinfo.ArchiveFormat)`|Gets the archive format.|
|<a id="member-new_entry_settings"></a><a id="member-new_entry_settings-399824deb19af82c9aff"></a>`new_entry_settings (read: aspose.zip.saving.SevenZipEntrySettings)`|Compression and encryption settings used for newly added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) items.|
### Methods
| Name | Description |
| :- | :- |
|[`create_entries(source_directory: str \| os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.sevenzip.SevenZipArchive`](#member-create_entries-421d7865f292ccd7821a)|Adds to the archive all files and directories recursively in the directory given.|
|[`create_entry(name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.saving.SevenZipEntrySettings \| None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry`](#member-create_entry-401ead9294baca6358cd)|Create a single entry within the archive.|
|[`create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings \| None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry`](#member-create_entry-92cb843c027adce9ca1b)|Create a single entry within the archive.|
|[`create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings, file_info: str \| os.PathLike[str], /) -> aspose.zip.sevenzip.SevenZipArchiveEntry`](#member-create_entry-be553c023dd1ad33bddf)|Create a single entry within the archive.|
|[`create_entry(name: str, path: str \| os.PathLike[str], open_immediately: bool = False, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings \| None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry`](#member-create_entry-49c1af2bfce529b882de)|Create a single entry within the archive.|
|[`extract_to_directory(destination_directory: str \| os.PathLike[str], /) -> None`](#member-extract_to_directory-1c74f84d04012752393d)|Extracts all the files in the archive to the directory provided.|
|[`extract_to_directory(destination_directory: str \| os.PathLike[str], password: str \| None = None, /) -> None`](#member-extract_to_directory-10485c7a6e2bb0aff32b)|Extracts all the files in the archive to the directory provided.|
|[`save(output: typing.BinaryIO, save_options: aspose.zip.saving.SevenZipArchiveSaveOptions \| None = None, /) -> None`](#member-save-c51502cba5253e9309d8)|Saves 7z archive to the stream provided.|
|[`save(destination_file_name: str \| os.PathLike[str], save_options: aspose.zip.saving.SevenZipArchiveSaveOptions \| None = None, /) -> None`](#member-save-15dc4d358eee698074c3)|Saves archive to a destination file provided.|
|[`save_split(arg0: str \| os.PathLike[str], arg1: aspose.zip.saving.SplitSevenZipArchiveSaveOptions) -> None`](#member-save_split-538896ebcfc31acad97e)|Saves multi-volume archive to destination directory provided.|
|<a id="member-__enter__"></a><a id="member-__enter__-df6bd77dd162008d5ab1"></a>`__enter__() -> aspose.zip.sevenzip.SevenZipArchive`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-__init__"></a><a id="member-__init__-566350052d7266e5fd7b"></a>

### `SevenZipArchive(new_entry_settings: aspose.zip.saving.SevenZipEntrySettings | None = None, /) -> None`

#### Parameters

`new_entry_settings` — Compression and encryption settings used for newly added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) items. If not specified, LZMA compression without encryption would be used.

<a id="member-__init__-37ca0489c330b481549b"></a>

### `SevenZipArchive(source_stream: typing.BinaryIO, options: aspose.zip.sevenzip.SevenZipLoadOptions, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`options` — Options to load existing archive with.

#### Raises

`ValueError` — `source_stream` is not seekable.

`ValueError` — `source_stream` is null.

`NotImplementedError` — The archive contains more than one coder. Now only LZMA compression supported.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

`OSError` — An I/O error occurs.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.sevenzip.SevenZipArchive.extract\_to\_directory](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/#member-extract_to_directory-10485c7a6e2bb0aff32b) method for decompressing.

<a id="member-__init__-6701406713533bb3c06a"></a>

### `SevenZipArchive(source_stream: typing.BinaryIO, password: str | None = None, /) -> None`

#### Parameters

`source_stream` — The source of the archive.

`password` — Optional password for decryption. If file names are encrypted, it must be present.

#### Raises

`ValueError` — `source_stream` is not seekable.

`ValueError` — `source_stream` is null.

`NotImplementedError` — The archive contains more than one coder. Now only LZMA compression supported.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Thrown if the source stream has been disposed.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.sevenzip.SevenZipArchive.extract\_to\_directory](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/#member-extract_to_directory-10485c7a6e2bb0aff32b) method for decompressing.

<a id="member-__init__-8b738a5bff5ecfeb7075"></a>

### `SevenZipArchive(path: str | os.PathLike[str], options: aspose.zip.sevenzip.SevenZipLoadOptions, /) -> None`

#### Parameters

`path` — The fully qualified or the relative path to the archive file.

`options` — Options to load existing archive with.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.sevenzip.SevenZipArchive.extract\_to\_directory](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/#member-extract_to_directory-10485c7a6e2bb0aff32b) method for decompressing.

<a id="member-__init__-b84a727a994dfe163834"></a>

### `SevenZipArchive(path: str | os.PathLike[str], password: str | None = None, /) -> None`

#### Parameters

`path` — The fully qualified or the relative path to the archive file.

`password` — Optional password for decryption. If file names are encrypted, it must be present.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

`FileNotFoundError` — The file is not found.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`OSError` — The file is already open.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

This constructor does not decompress any entry. See [aspose.zip.sevenzip.SevenZipArchive.extract\_to\_directory](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/#member-extract_to_directory-10485c7a6e2bb0aff32b) method for decompressing.

<a id="member-__init__-a3bbc8492999d5029d87"></a>

### `SevenZipArchive(parts: typing.Sequence[str], password: str | None = None, /) -> None`

#### Parameters

`parts` — Paths to each segment of multi-volume 7z archive respecting order

`password` — Optional password for decryption. If file names are encrypted, it must be present.

#### Raises

`ValueError` — `parts` is null.

`ValueError` — `parts` has no entries.The path to a file is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to a file is denied.

`OSError` — The specified path to a part, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at a path contains a colon (:) in the middle of the string.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`FileNotFoundError` — The specified path is invalid, such as being on an unmapped drive.

`FileNotFoundError` — The file is not found.

`OSError` — The file is already open.

<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>

### `file_entries (read: typing.Iterable[aspose.zip.IArchiveFileEntry])`

#### Remarks

Archives for compression only, such as gzip, bzip2, lzip, lzma, lz4, xz, z consist of the single record - the archive itself.

<a id="member-create_entries"></a><a id="member-create_entries-421d7865f292ccd7821a"></a>

### `create_entries(source_directory: str | os.PathLike[str], include_root_directory: bool = True, /) -> aspose.zip.sevenzip.SevenZipArchive`

#### Parameters

`source_directory` — Directory to compress.

`include_root_directory` — Indicates whether to include the root directory itself or not.

#### Returns

The archive with entries composed.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — `source_directory` is `null`.

<a id="member-create_entry"></a><a id="member-create_entry-401ead9294baca6358cd"></a>

### `create_entry(name: str, stream_provider: typing.Callable[[], typing.BinaryIO], new_entry_settings: aspose.zip.saving.SevenZipEntrySettings | None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry`

#### Parameters

`name` — The name of the entry.

`stream_provider` — The method providing input stream for the entry.

`new_entry_settings` — Compression and encryption settings used for added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) item. Individual compression settings is ignored in case of solid compression, see [aspose.zip.saving.SevenZipEntrySettings.solid](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/#member-solid-7696b88b7beee830e149).

#### Returns

SevenZip entry instance.

#### Raises

`RuntimeError` — The archive is instantiated for decompression

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — The `name` is null or empty.

<a id="member-create_entry-92cb843c027adce9ca1b"></a>

### `create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings | None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

`new_entry_settings` — Compression and encryption settings used for added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) item. Individual compression settings is ignored in case of solid compression, see [aspose.zip.saving.SevenZipEntrySettings.solid](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/#member-solid-7696b88b7beee830e149).

#### Returns

Zip entry instance.

#### Raises

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — The `name` is null or empty.

<a id="member-create_entry-be553c023dd1ad33bddf"></a>

### `create_entry(name: str, source: typing.BinaryIO, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings, file_info: str | os.PathLike[str], /) -> aspose.zip.sevenzip.SevenZipArchiveEntry`

#### Parameters

`name` — The name of the entry.

`source` — The input stream for the entry.

`new_entry_settings` — Compression and encryption settings used for added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) item. Individual compression settings is ignored in case of solid compression, see [aspose.zip.saving.SevenZipEntrySettings.solid](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/#member-solid-7696b88b7beee830e149).

`file_info` — The metadata of file or folder to be compressed.

#### Returns

SevenZip entry instance.

#### Raises

`RuntimeError` — Both `source` and `file_info` are null or `source` is null and `file_info` stands for directory.

`RuntimeError` — Archive has been disposed and cannot be used.

`ValueError` — The `name` is null or empty. - or - Passwords for content and for archive header differ.

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `file_info` parameter does not affect the entry name.

 

`file_info` can refer to System.IO.DirectoryInfo if the entry is directory.

<a id="member-create_entry-49c1af2bfce529b882de"></a>

### `create_entry(name: str, path: str | os.PathLike[str], open_immediately: bool = False, new_entry_settings: aspose.zip.saving.SevenZipEntrySettings | None = None, /) -> aspose.zip.sevenzip.SevenZipArchiveEntry`

#### Parameters

`name` — The name of the entry.

`path` — The fully qualified name of the new file, or the relative file name to be compressed.

`open_immediately` — True, if open the file immediately, otherwise open the file on archive saving.

`new_entry_settings` — Compression and encryption settings used for added [SevenZipArchiveEntry](/zip/python-net/aspose.zip.sevenzip/sevenziparchiveentry/) item. Individual compression settings is ignored in case of solid compression, see [aspose.zip.saving.SevenZipEntrySettings.solid](/zip/python-net/aspose.zip.saving/sevenzipentrysettings/#member-solid-7696b88b7beee830e149).

#### Returns

Zip entry instance.

#### Raises

`ValueError` — `path` is null.

`ValueError` — The `path` is empty, contains only white spaces, or contains invalid characters. - or - The `name` is null or empty.

`PermissionError` — Access to file `path` is denied.

`OSError` — The specified `path`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `path` contains a colon (:) in the middle of the string.

#### Remarks

The entry name is solely set within `name` parameter. The file name provided in `path` parameter does not affect the entry name.

 

If the file is opened immediately with `open_immediately` parameter it becomes blocked until archive is saved.

<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-1c74f84d04012752393d"></a>

### `extract_to_directory(destination_directory: str | os.PathLike[str], /) -> None`

#### Parameters

`destination_directory` — The path to the directory to place the extracted files in.

#### Raises

`ValueError` — `destination_directory` is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, a path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — `destination_directory` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

#### Remarks

If the directory does not exist, it will be created.

<a id="member-extract_to_directory-10485c7a6e2bb0aff32b"></a>

### `extract_to_directory(destination_directory: str | os.PathLike[str], password: str | None = None, /) -> None`

#### Parameters

`destination_directory` — The path to the directory to place the extracted files in.

`password` — Optional password for content decryption.

#### Raises

`ValueError` — `destination_directory` is null.

`OSError` — The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").

`ValueError` — `destination_directory` is a zero-length string, contains only white space, or contains one or more invalid characters. You can query for invalid characters by using the System.IO.Path.GetInvalidPathChars method. -or- path is prefixed with, or contains, only a colon character (:).

`OSError` — The directory specified by path is a file. -or- The network name is not known.

[`aspose.zip.InvalidDataError`](/zip/python-net/aspose.zip/invaliddataerror/) — The archive is corrupted.

`RuntimeError` — Archive has been disposed and cannot be used.

[`aspose.zip.OperationCanceledError`](/zip/python-net/aspose.zip/operationcancelederror/) — In .NET Framework 4.0 and above: Thrown when the extraction is canceled via the provided cancellation token.

#### Remarks

If the directory does not exist, it will be created.

 

`password` is used for content decryption only. If file names are encrypted provide password in [aspose.zip.sevenzip.SevenZipArchive.\_\_init\_\_](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/#member-__init__-b84a727a994dfe163834), [aspose.zip.sevenzip.SevenZipArchive.\_\_init\_\_](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/#member-__init__-6701406713533bb3c06a), [aspose.zip.sevenzip.SevenZipArchive.\_\_init\_\_](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/#member-__init__-37ca0489c330b481549b) or [aspose.zip.sevenzip.SevenZipArchive.\_\_init\_\_](/zip/python-net/aspose.zip.sevenzip/sevenziparchive/#member-__init__-37ca0489c330b481549b) constructor.

<a id="member-save"></a><a id="member-save-c51502cba5253e9309d8"></a>

### `save(output: typing.BinaryIO, save_options: aspose.zip.saving.SevenZipArchiveSaveOptions | None = None, /) -> None`

#### Parameters

`output` — Destination stream.

`save_options` — Options for archive saving.

#### Raises

`ValueError` — `output` does not support seeking.

`ValueError` — `output` is null.

`RuntimeError` — Encoder failed to compress data.

`RuntimeError` — Archive has been disposed and cannot be used.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

`output` must be seekable.

<a id="member-save-15dc4d358eee698074c3"></a>

### `save(destination_file_name: str | os.PathLike[str], save_options: aspose.zip.saving.SevenZipArchiveSaveOptions | None = None, /) -> None`

#### Parameters

`destination_file_name` — The path of the archive to be created. If the specified file name points to an existing file, it will be overwritten.

`save_options` — Options for archive saving.

#### Raises

`ValueError` — `destination_file_name` is null.

`ValueError` — The `destination_file_name` is empty, contains only white spaces, or contains invalid characters.

`PermissionError` — Access to file `destination_file_name` is denied.

`OSError` — The specified `destination_file_name`, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.

[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/) — File at `destination_file_name` contains a colon (:) in the middle of the string.

`RuntimeError` — Archive has been disposed and cannot be used.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

`RuntimeError` — Encoder failed to compress data.

#### Remarks

It is possible to save an archive to the same path as it was loaded from. However, this is not recommended because this approach uses copying to a temporary file.

<a id="member-save_split"></a><a id="member-save_split-538896ebcfc31acad97e"></a>

### `save_split(arg0: str | os.PathLike[str], arg1: aspose.zip.saving.SplitSevenZipArchiveSaveOptions) -> None`

#### Parameters

`arg0` — The path to the directory where archive segments to be created.

`arg1` — Options for archive saving, including file name.

#### Raises

`ValueError` — `arg0` is null.

`ValueError` — `arg0` contains invalid characters such as ", &gt;, &lt;, or |.

`OSError` — The specified path exceeds the system-defined maximum length.

`RuntimeError` — Archive has been disposed and cannot be used.

`EOFError` — Thrown when the end of the stream is reached before the expected number of bytes are read.

#### Remarks

This method composes several (`n`) files filename.7z.001, filename.7z.002, ..., filename.7z.(n).

### See Also

* namespace [aspose.zip.sevenzip](/zip/python-net/aspose.zip.sevenzip/)
* assembly [Aspose.Zip](/zip/python-net/)

