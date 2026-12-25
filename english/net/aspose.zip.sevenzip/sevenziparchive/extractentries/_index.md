---
title: SevenZipArchive.ExtractEntries
second_title: Aspose.ZIP for .NET API Reference
description: SevenZipArchive method. Extracts all the files in the archive to streams provided by caller
type: docs
weight: 70
url: /net/aspose.zip.sevenzip/sevenziparchive/extractentries/
---
## SevenZipArchive.ExtractEntries method

Extracts all the files in the archive to streams provided by caller.

```csharp
public void ExtractEntries(Func<SevenZipArchiveEntry, Stream> streamProvider, 
    string password = null)
```

| Parameter | Type | Description |
| --- | --- | --- |
| streamProvider | Func`2 | The path to the directory to place the extracted files in. |
| password | String | Optional password for content decryption. |

### See Also

* class [SevenZipArchiveEntry](../../sevenziparchiveentry/)
* class [SevenZipArchive](../)
* namespace [Aspose.Zip.SevenZip](../../sevenziparchive/)
* assembly [Aspose.Zip](../../../)


