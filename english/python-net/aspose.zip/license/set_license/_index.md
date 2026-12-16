---
title: set_license method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.zip/license/set_license/
---

<a id="member-set_license"></a>

## set\_license(stream) {#member-set_license-8f550ad80774379e46fb}

Licenses the component.

```python
def set_license(self, stream: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|A stream that contains the license.|

### Remarks

Use this method to load a license from a stream.

## set\_license(license\_name) {#member-set_license-1d3a7a16b8ad1393170e}

Licenses the component.

```python
def set_license(self, license_name: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`license_name`|`str \| os.PathLike[str]`|Path to the license file. Use an empty string to switch to evaluation mode.|

### Remarks

Use this method to load a license from a file.

## See Also

* module [aspose.zip](/zip/python-net/aspose.zip/)
* class [License](/zip/python-net/aspose.zip/license/)

