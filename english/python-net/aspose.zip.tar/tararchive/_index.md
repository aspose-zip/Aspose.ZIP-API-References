---
title: TarArchive
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.tar/tararchive/
---

## TarArchive class

This class represents a tar archive file. Use it to compose, extract, or update tar archives.

**Inheritance:** [aspose.zip.IArchive](/zip/python-net/aspose.zip/iarchive/)

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-a23a4fa2d4ee9d6db1c3"></a>[`TarArchive()`](/zip/python-net/aspose.zip.tar/tararchive/__init__/#member-__init__-a23a4fa2d4ee9d6db1c3)|Initializes a new instance of the [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) class.|
|<a id="member-__init__-99a5073eb68a1657b3d0"></a>[`TarArchive(source_stream, load_options)`](/zip/python-net/aspose.zip.tar/tararchive/__init__/#member-__init__-99a5073eb68a1657b3d0)|Initializes a new instance of the [Archive](/zip/python-net/aspose.zip/archive/) class and composes an entry list can be extracted from the archive.|
|<a id="member-__init__-1b5e24890faa8f644bdf"></a>[`TarArchive(path, load_options)`](/zip/python-net/aspose.zip.tar/tararchive/__init__/#member-__init__-1b5e24890faa8f644bdf)|Initializes a new instance of the [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) class and composes an entry list can be extracted from the archive.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-entries"></a><a id="member-entries-bdd614c5a24b934e65d6"></a>[`entries`](/zip/python-net/aspose.zip.tar/tararchive/entries/)|Gets entries of [TarEntry](/zip/python-net/aspose.zip.tar/tarentry/) type constituting the archive.|
|<a id="member-file_entries"></a><a id="member-file_entries-dd47d4acd01263270765"></a>[`file_entries`](/zip/python-net/aspose.zip.tar/tararchive/file_entries/)|Gets entries of [IArchiveFileEntry](/zip/python-net/aspose.zip/iarchivefileentry/) type constituting the archive.|
|<a id="member-format"></a><a id="member-format-3306d73152c7b42ac466"></a>[`format`](/zip/python-net/aspose.zip.tar/tararchive/format/)|Gets the archive format.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__enter__"></a><a id="member-__enter__-13806ff02faf0cf79516"></a>[`__enter__()`](/zip/python-net/aspose.zip.tar/tararchive/__enter__/)|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>[`__exit__(exc_type, exc, tb)`](/zip/python-net/aspose.zip.tar/tararchive/__exit__/)|Exits the context.|
|<a id="member-create_entries"></a><a id="member-create_entries-f515406d3f3862ad9b53"></a>[`create_entries(source_directory, include_root_directory)`](/zip/python-net/aspose.zip.tar/tararchive/create_entries/)|Adds to the archive all the files and directories recursively in the directory given.|
|<a id="member-create_entry"></a><a id="member-create_entry-fb73e01ab17c0c20009d"></a>[`create_entry(name, source, file_info)`](/zip/python-net/aspose.zip.tar/tararchive/create_entry/#member-create_entry-fb73e01ab17c0c20009d)|Create a single entry within the archive.|
|<a id="member-create_entry-93cb0dc9fada32c0b273"></a>[`create_entry(name, path, open_immediately)`](/zip/python-net/aspose.zip.tar/tararchive/create_entry/#member-create_entry-93cb0dc9fada32c0b273)|Create a single entry within the archive.|
|<a id="member-delete_entry"></a><a id="member-delete_entry-e07e3367d13da1d6d654"></a>[`delete_entry(entry)`](/zip/python-net/aspose.zip.tar/tararchive/delete_entry/#member-delete_entry-e07e3367d13da1d6d654)|Removes the first occurrence of a specific entry from the entry list.|
|<a id="member-delete_entry-15cb3111a092b3dd9b12"></a>[`delete_entry(entry_index)`](/zip/python-net/aspose.zip.tar/tararchive/delete_entry/#member-delete_entry-15cb3111a092b3dd9b12)|Removes the entry from the entry list by index.|
|<a id="member-extract_to_directory"></a><a id="member-extract_to_directory-8a1cad4c5f3cb369a44a"></a>[`extract_to_directory(arg0)`](/zip/python-net/aspose.zip.tar/tararchive/extract_to_directory/)|Extracts all the files in the archive to the directory provided.|
|<a id="member-from_g_zip"></a><a id="member-from_g_zip-d36027cb52377332f583"></a>[`from_g_zip(source)`](/zip/python-net/aspose.zip.tar/tararchive/from_g_zip/#member-from_g_zip-d36027cb52377332f583)|Extracts supplied gzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: gzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_g_zip-43883c17bc792d2ed982"></a>[`from_g_zip(path)`](/zip/python-net/aspose.zip.tar/tararchive/from_g_zip/#member-from_g_zip-43883c17bc792d2ed982)|Extracts supplied gzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: gzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_l_zip"></a><a id="member-from_l_zip-31704f7808bc9cf65516"></a>[`from_l_zip(source)`](/zip/python-net/aspose.zip.tar/tararchive/from_l_zip/#member-from_l_zip-31704f7808bc9cf65516)|Extracts supplied lzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: lzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_l_zip-b0368da9b5c15e157b6c"></a>[`from_l_zip(path)`](/zip/python-net/aspose.zip.tar/tararchive/from_l_zip/#member-from_l_zip-b0368da9b5c15e157b6c)|Extracts supplied lzip archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: lzip archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_lz4"></a><a id="member-from_lz4-d9491d187843ef040923"></a>[`from_lz4(source)`](/zip/python-net/aspose.zip.tar/tararchive/from_lz4/#member-from_lz4-d9491d187843ef040923)|Extracts supplied LZ4 archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: LZ4 archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_lz4-facb7017ebfc641b45eb"></a>[`from_lz4(path)`](/zip/python-net/aspose.zip.tar/tararchive/from_lz4/#member-from_lz4-facb7017ebfc641b45eb)|Extracts supplied LZ4 archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: LZ4 archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_lzma"></a><a id="member-from_lzma-ceb0131e71e100d9718f"></a>[`from_lzma(source)`](/zip/python-net/aspose.zip.tar/tararchive/from_lzma/#member-from_lzma-ceb0131e71e100d9718f)|Extracts supplied LZMA archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: LZMA archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_lzma-80c2f5b664014fcd6a57"></a>[`from_lzma(path)`](/zip/python-net/aspose.zip.tar/tararchive/from_lzma/#member-from_lzma-80c2f5b664014fcd6a57)|Extracts supplied LZMA archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: LZMA archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_xz"></a><a id="member-from_xz-16b13793d9617127d5a0"></a>[`from_xz(source)`](/zip/python-net/aspose.zip.tar/tararchive/from_xz/#member-from_xz-16b13793d9617127d5a0)|Extracts supplied xz format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: xz archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_xz-953942cd744fd7bb1294"></a>[`from_xz(path)`](/zip/python-net/aspose.zip.tar/tararchive/from_xz/#member-from_xz-953942cd744fd7bb1294)|Extracts supplied xz format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: xz archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_z"></a><a id="member-from_z-2cd39f3d1e170d68cd15"></a>[`from_z(source)`](/zip/python-net/aspose.zip.tar/tararchive/from_z/#member-from_z-2cd39f3d1e170d68cd15)|Extracts supplied Z format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: Z archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_z-07a7e007709c1d134feb"></a>[`from_z(path)`](/zip/python-net/aspose.zip.tar/tararchive/from_z/#member-from_z-07a7e007709c1d134feb)|Extracts supplied Z format archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: Z archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_zstandard"></a><a id="member-from_zstandard-4ef7e3fb8c599c143b8c"></a>[`from_zstandard(source)`](/zip/python-net/aspose.zip.tar/tararchive/from_zstandard/#member-from_zstandard-4ef7e3fb8c599c143b8c)|Extracts supplied Zstandard archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: Zstandard archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-from_zstandard-9c42c947d69a54c6722f"></a>[`from_zstandard(path)`](/zip/python-net/aspose.zip.tar/tararchive/from_zstandard/#member-from_zstandard-9c42c947d69a54c6722f)|Extracts supplied Zstandard archive and composes [TarArchive](/zip/python-net/aspose.zip.tar/tararchive/) from extracted data. <br/><br/>Important: Zstandard archive is fully extracted within this method, its content is kept internally. Beware of memory consumption.<br/><br/>|
|<a id="member-save"></a><a id="member-save-420d408a72bb440e4122"></a>[`save(output, format)`](/zip/python-net/aspose.zip.tar/tararchive/save/#member-save-420d408a72bb440e4122)|Saves archive to the stream provided.|
|<a id="member-save-a9be51482de87f800eb9"></a>[`save(destination_file_name, format)`](/zip/python-net/aspose.zip.tar/tararchive/save/#member-save-a9be51482de87f800eb9)|Saves archive to a destination file provided.|
|<a id="member-save_gzipped"></a><a id="member-save_gzipped-1fe4498138b657355de2"></a>[`save_gzipped(output, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_gzipped/#member-save_gzipped-1fe4498138b657355de2)|Saves archive to the stream with gzip compression.|
|<a id="member-save_gzipped-2ee441938a31516af53b"></a>[`save_gzipped(path, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_gzipped/#member-save_gzipped-2ee441938a31516af53b)|Saves archive to the file by path with gzip compression.|
|<a id="member-save_lz4_compressed"></a><a id="member-save_lz4_compressed-36f8386f6aac314db3b8"></a>[`save_lz4_compressed(output, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_lz4_compressed/#member-save_lz4_compressed-36f8386f6aac314db3b8)|Saves archive to the stream with LZ4 compression.|
|<a id="member-save_lz4_compressed-3a31b4469ebc56b5be70"></a>[`save_lz4_compressed(path, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_lz4_compressed/#member-save_lz4_compressed-3a31b4469ebc56b5be70)|Saves archive to the file by path with LZ4 compression.|
|<a id="member-save_lzipped"></a><a id="member-save_lzipped-108129ff350c2d9c6825"></a>[`save_lzipped(output, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_lzipped/#member-save_lzipped-108129ff350c2d9c6825)|Saves archive to the stream with lzip compression.|
|<a id="member-save_lzipped-6284b2eb3f53d1a18f99"></a>[`save_lzipped(path, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_lzipped/#member-save_lzipped-6284b2eb3f53d1a18f99)|Saves archive to the file by path with lzip compression.|
|<a id="member-save_lzma_compressed"></a><a id="member-save_lzma_compressed-747a5fd1229083148e3d"></a>[`save_lzma_compressed(output, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_lzma_compressed/#member-save_lzma_compressed-747a5fd1229083148e3d)|Saves archive to the stream with LZMA compression.|
|<a id="member-save_lzma_compressed-fdd40abc20c545ebb9cf"></a>[`save_lzma_compressed(path, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_lzma_compressed/#member-save_lzma_compressed-fdd40abc20c545ebb9cf)|Saves archive to the file by path with lzma compression.|
|<a id="member-save_xz_compressed"></a><a id="member-save_xz_compressed-f08732184ff87ad82317"></a>[`save_xz_compressed(output, format, settings)`](/zip/python-net/aspose.zip.tar/tararchive/save_xz_compressed/#member-save_xz_compressed-f08732184ff87ad82317)|Saves archive to the stream with xz compression.|
|<a id="member-save_xz_compressed-2f393df2f1b3526fa86f"></a>[`save_xz_compressed(path, format, settings)`](/zip/python-net/aspose.zip.tar/tararchive/save_xz_compressed/#member-save_xz_compressed-2f393df2f1b3526fa86f)|Saves archive to the path by path with xz compression.|
|<a id="member-save_z_compressed"></a><a id="member-save_z_compressed-4ba6dbf0e1d259827194"></a>[`save_z_compressed(output, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_z_compressed/#member-save_z_compressed-4ba6dbf0e1d259827194)|Saves archive to the stream with Z compression.|
|<a id="member-save_z_compressed-f7bd483f6b79c7af7de9"></a>[`save_z_compressed(path, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_z_compressed/#member-save_z_compressed-f7bd483f6b79c7af7de9)|Saves archive to the path by path with Z compression.|
|<a id="member-save_zstandard"></a><a id="member-save_zstandard-1087beeff3ee5b9d7711"></a>[`save_zstandard(output, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_zstandard/#member-save_zstandard-1087beeff3ee5b9d7711)|Saves archive to the stream with Zstandard compression.|
|<a id="member-save_zstandard-5ce8c5006c709c7d4ce5"></a>[`save_zstandard(path, format)`](/zip/python-net/aspose.zip.tar/tararchive/save_zstandard/#member-save_zstandard-5ce8c5006c709c7d4ce5)|Saves archive to the file by path with Zstandard compression.|

### See Also

* namespace [aspose.zip.tar](/zip/python-net/aspose.zip.tar/)
* assembly [Aspose.Zip](/zip/python-net/)

