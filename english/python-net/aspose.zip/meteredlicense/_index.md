---
title: MeteredLicense
second_title: Aspose.Zip for Python via .NET API Reference
description: 
type: docs
weight: 150
url: /python-net/aspose.zip/meteredlicense/
---

## MeteredLicense class

Provides methods to set metered key.

The MeteredLicense type exposes the following members:

## Own members

### Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-ebd1cd7ecf15478baa2f"></a>`MeteredLicense() -> None`| |
### Methods
| Name | Description |
| :- | :- |
|[`static get_consumption_credit() -> decimal.Decimal`](#member-get_consumption_credit-b7b04b254a6b65227aa4)|Gets consumption credit.|
|[`static get_consumption_quantity() -> decimal.Decimal`](#member-get_consumption_quantity-b3c4d9882705189283cb)|Gets consumption file size.|
|<a id="member-reset_metered_key"></a><a id="member-reset_metered_key-6e004ad7bff08ea843f5"></a>`reset_metered_key() -> None`|Removes previously setup license.|
|[`set_metered_key(arg0: str, arg1: str) -> None`](#member-set_metered_key-a5b8a5c80c5bc8f31b77)|Sets metered public and private keys.|

<a id="member-get_consumption_credit"></a><a id="member-get_consumption_credit-b7b04b254a6b65227aa4"></a>

### `static get_consumption_credit() -> decimal.Decimal`

#### Returns

Returns the number of consumed credit points.

<a id="member-get_consumption_quantity"></a><a id="member-get_consumption_quantity-b3c4d9882705189283cb"></a>

### `static get_consumption_quantity() -> decimal.Decimal`

#### Returns

Returns the number of consumed bytes.

<a id="member-set_metered_key"></a><a id="member-set_metered_key-a5b8a5c80c5bc8f31b77"></a>

### `set_metered_key(arg0: str, arg1: str) -> None`

#### Parameters

`arg0` — The public key.

`arg1` — The private key.

#### Remarks

If you purchase metered license, this API should be called on application startup, normally, this is enough. However, if metered fails to upload consumption data during 24 hours period, the license will be set to evaluation status. To avoid such case, you should regularly check the license status If it is evaluation status, call this API again.

### See Also

* namespace [aspose.zip](/zip/python-net/aspose.zip/)
* assembly [Aspose.Zip](/zip/python-net/)

