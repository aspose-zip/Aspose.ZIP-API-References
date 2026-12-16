---
title: extract_to_directory method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.zip.rar/rararchive/extract_to_directory/
---

<a id="member-extract_to_directory"></a>

## extract\_to\_directory(destination\_directory) {#member-extract_to_directory-1c74f84d04012752393d}

Extracts all the files in the archive to the directory provided.

```python
def extract_to_directory(self, destination_directory: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_directory`|`str \| os.PathLike[str]`|The path to the directory to place the extracted files in.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination_directory` is `None`.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").|
|`ValueError`|The path is empty, consists solely of whitespace, or contains invalid characters.|
|`OSError`|The directory specified by path is a file. -or- The network name is not known.|
|`RuntimeError`|Archive has been closed and cannot be used.|

### Remarks

If the directory does not exist, it will be created.

 

For extraction encrypted `RarArchive` use [aspose.zip.rar.RarArchiveLoadOptions.decryption\_password](/zip/python-net/aspose.zip.rar/rararchiveloadoptions/decryption_password/#member-decryption_password-73db77ccea8e871f1ce3)

## extract\_to\_directory(destination\_directory, password) {#member-extract_to_directory-10485c7a6e2bb0aff32b}

Extracts all the files in the archive to the directory provided.

```python
def extract_to_directory(self, destination_directory: str | os.PathLike[str], password: str | None = None, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`destination_directory`|`str \| os.PathLike[str]`|The path to the directory to place the extracted files in.|
|`password`|`str \| None`|Optional password for decryption.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|`destination_directory` is `None`.|
|`OSError`|The specified path, file name, or both exceed the system-defined maximum length.|
|[`aspose.zip.OperationNotSupportedError`](/zip/python-net/aspose.zip/operationnotsupportederror/)|If the directory does not exist, the path contains a colon character (:) that is not part of a drive label ("C:\\").|
|`ValueError`|The path is empty, consists solely of whitespace, or contains invalid characters.|
|`OSError`|The directory specified by path is a file. -or- The network name is not known.|
|`RuntimeError`|Archive has been closed and cannot be used.|

### Remarks

If the directory does not exist, it will be created.

## See Also

* module [aspose.zip.rar](/zip/python-net/aspose.zip.rar/)
* class [RarArchive](/zip/python-net/aspose.zip.rar/rararchive/)

