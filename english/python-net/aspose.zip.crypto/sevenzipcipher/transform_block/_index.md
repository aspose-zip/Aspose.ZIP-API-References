---
title: transform_block method
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.zip.crypto/sevenzipcipher/transform_block/
---

<a id="member-transform_block"></a>

## SevenZipCipher.transform\_block method {#member-transform_block-7abe6127faf761de9127}

Transforms the specified region of the input byte array and copies the resulting transform to the specified region of the output byte array.

```python
def transform_block(self, arg0: bytes | bytearray | memoryview | typing.Sequence[int], arg1: int, arg2: int, arg3: bytes | bytearray | memoryview | typing.Sequence[int], arg4: int) -> int:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`bytes \| bytearray \| memoryview \| typing.Sequence[int]`|The input for which to compute the transform.|
|`arg1`|`int`|The offset into the input byte array from which to begin using data.|
|`arg2`|`int`|The number of bytes in the input byte array to use as data.|
|`arg3`|`bytes \| bytearray \| memoryview \| typing.Sequence[int]`|The output to which to write the transform.|
|`arg4`|`int`|The offset into the output byte array from which to begin writing data.|

## See Also

* module [aspose.zip.crypto](/zip/python-net/aspose.zip.crypto/)
* class [SevenZipCipher](/zip/python-net/aspose.zip.crypto/sevenzipcipher/)

