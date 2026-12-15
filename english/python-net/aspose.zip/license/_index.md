---
title: License
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 140
url: /python-net/aspose.zip/license/
---

## License class

Provides methods to license the component.

The License type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-8e00ec4a3195d200d7ed"></a>`License() -> None`|Initializes a new instance of the [License](/zip/python-net/aspose.zip/license/) class.|
### Methods
| Name | Description |
| :- | :- |
|[`set_license(stream: typing.BinaryIO, /) -> None`](#member-set_license-8f550ad80774379e46fb)|Licenses the component.|
|[`set_license(license_name: str \| os.PathLike[str], /) -> None`](#member-set_license-1d3a7a16b8ad1393170e)|Licenses the component.|

<a id="member-set_license"></a><a id="member-set_license-8f550ad80774379e46fb"></a>

### `set_license(stream: typing.BinaryIO, /) -> None`

#### Parameters

`stream` — A stream that contains the license.

#### Remarks

Use this method to load a license from a stream.

<a id="member-set_license-1d3a7a16b8ad1393170e"></a>

### `set_license(license_name: str | os.PathLike[str], /) -> None`

#### Parameters

`license_name` — Can be a full or short file name or name of an embedded resource. Use an empty string to switch to evaluation mode.

#### Remarks

Tries to find the license in the following locations: 1. Explicit path. 2. The folder that contains the Aspose component assembly. 3. The folder that contains the client's calling assembly. 4. The folder that contains the entry (startup) assembly. 5. An embedded resource in the client's calling assembly. Note:On the .NET Compact Framework, tries to find the license only in these locations: 1. Explicit path. 2. An embedded resource in the client's calling assembly. 2. The folder that contains the Aspose component JAR file. 3. The folder that contains the client's calling JAR file.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

