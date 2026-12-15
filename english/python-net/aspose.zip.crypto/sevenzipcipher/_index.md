---
title: SevenZipCipher
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.zip.crypto/sevenzipcipher/
---

## SevenZipCipher class

Base class for AES cipher used for 7-zip encryption.

The SevenZipCipher type exposes the following members:

## Own members

### Properties
| Name | Description |
| :- | :- |
|<a id="member-can_reuse_transform"></a><a id="member-can_reuse_transform-15f6c2d4f073883c5e05"></a>`can_reuse_transform (read: bool)`|Gets a value indicating whether the current transform can be reused.|
|<a id="member-can_transform_multiple_blocks"></a><a id="member-can_transform_multiple_blocks-18165787f9588dd8a410"></a>`can_transform_multiple_blocks (read: bool)`|Gets a value indicating whether multiple blocks can be transformed.|
|<a id="member-input_block_size"></a><a id="member-input_block_size-9fa43aa6c611d75158ca"></a>`input_block_size (read: int)`|Gets the input block size.|
|<a id="member-output_block_size"></a><a id="member-output_block_size-e0d3d64512a6354c5c82"></a>`output_block_size (read: int)`|Gets the output block size.|
### Methods
| Name | Description |
| :- | :- |
|[`transform_block(arg0: bytes \| bytearray \| memoryview \| typing.Sequence[int], arg1: int, arg2: int, arg3: bytes \| bytearray \| memoryview \| typing.Sequence[int], arg4: int) -> int`](#member-transform_block-7abe6127faf761de9127)|Transforms the specified region of the input byte array and copies the resulting transform to the specified region of the output byte array.|
|[`transform_final_block(arg0: bytes \| bytearray \| memoryview \| typing.Sequence[int], arg1: int, arg2: int) -> bytes`](#member-transform_final_block-46e73c8688e6eb58cda2)|Transforms the specified region of the specified byte array.|
|<a id="member-__enter__"></a><a id="member-__enter__-2a6049d53bdc4c5bcb6b"></a>`__enter__() -> aspose.zip.crypto.SevenZipCipher`|Enters the context.|
|<a id="member-__exit__"></a><a id="member-__exit__-9fc969c6e4ff0f9f0c2b"></a>`__exit__(exc_type: type[BaseException] \| None, exc: BaseException \| None, tb: types.TracebackType \| None) -> None`|Exits the context.|

<a id="member-transform_block"></a><a id="member-transform_block-7abe6127faf761de9127"></a>

### `transform_block(arg0: bytes | bytearray | memoryview | typing.Sequence[int], arg1: int, arg2: int, arg3: bytes | bytearray | memoryview | typing.Sequence[int], arg4: int) -> int`

#### Parameters

`arg0` — The input for which to compute the transform.

`arg1` — The offset into the input byte array from which to begin using data.

`arg2` — The number of bytes in the input byte array to use as data.

`arg3` — The output to which to write the transform.

`arg4` — The offset into the output byte array from which to begin writing data.

<a id="member-transform_final_block"></a><a id="member-transform_final_block-46e73c8688e6eb58cda2"></a>

### `transform_final_block(arg0: bytes | bytearray | memoryview | typing.Sequence[int], arg1: int, arg2: int) -> bytes`

#### Parameters

`arg0` — The input for which to compute the transform.

`arg1` — The offset into the input byte array from which to begin using data.

`arg2` — The number of bytes in the input byte array to use as data.

#### Returns

The computed transform.

### See Also

* namespace [aspose.zip.crypto](/zip/python-net/aspose.zip.crypto/)
* assembly [Aspose.Zip](/zip/python-net/)

